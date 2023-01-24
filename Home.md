# Smart Contract Technical Information
## 1. Background
**NOTE:** For the mvp, all users interacting with the vault frontend will be required to sign up and generate a nautilus wallet. 

This document provides technical documentation on the smart contract used for the NTC MVP. The smart contract is deployed on the Algorand network and is built using the Python library for Teal - [Pyteal](https://github.com/algorand/pyteal). [Teal](https://developer.algorand.org/docs/get-details/dapps/avm/teal/#:~:text=Smart%20contracts%20and%20smart%20signatures,Algorand%20Virtual%20Machine%20(AVM)) is Algorand's smart contract language. 

The smart contract acts as a governing body to a data pool. This document will run through the PyTeal code of the smart contract and describe the methods to interact with it. 
The code will be split into two steps, the initialisation of the smart contract and an explanation of each subroutine within the code. 
We use the [Algorand Javascript SDK](https://github.com/algorand/js-algorand-sdk) version 1.23.2 to automate the creation of a smart contract on the NTC frontend signed by the data pool creators nautilus wallet.

Note on terminology:
* Dataset: this is the actual data that is uploaded and stored, e.g. a json, csv, excel, binary, or other file format
* Data pool: this represents a dataset and the characteristics of the dataset (e.g. the schema) the operations allowed on the data (e.g. DRTs), the smart contract managing these operations, and any metadata stored about the data.
* Data package: A dataset along with its schema definition and public and private metadata
* Combined data pool: A type of data pool that comprises a group of data pools, each with datasets originating from a different user
* Data entity: A constituent data pool that is part of a combined data pool

## 2. Smart Contract Initialisation (approval program)
Any smart contract on Algorand consists of an approval program and a clearance program. The latter simply approves all requests, therefore let’s just focus on the former. The [approval program](https://developer.algorand.org/docs/get-details/dapps/smart-contracts/frontend/apps/#the-lifecycle-of-a-stateful-smart-contract) handles the main logic of the application. 

In this explanation we assume that the user who uploaded a dataset and created a data pool is the user who signed and deployed the smart contract. 
Lets start by defining the constants used in the smart contract app development.
```python
def approval():
     # Stored global variables
    global_data_package_hash = Bytes("data_package_hash")                   # The hash of the data pool
    global_enclave_address = Bytes("enclave_address")                       # The account of the nautilus wallet   
    global_append_asset_id = Bytes("global_append_asset_id")                # Asset ID of append token
    global_drt_counter= Bytes("drt_counter")                                # Counter of available DRTs
    global_drt_payment_row_average = Bytes("drt_payment_row_average")       # Computational variable for royalty fees
    global_dataset_total_rows = Bytes("dataset_total_rows")                 # Computational variable for royalty fees
    global_total_fees = Bytes("total_fees")                                 # Current total fees available
    global_new_contributor = Bytes("new_contributor_asset")                 # Outstanding contributor token to be added into box storage
    global_new_contributor_address = Bytes("new_contributor_address")       # Outstanding contributor token address to be claimed
    global_new_contributor_variables = Bytes("new_contributor_variables")   # Outstanding contributor token variables to be claimed
    global_init = Bytes("init_progress")                                    # Smart Contract initialisation progress variable
    
    # Methods
    op_create_drt = Bytes("create_drt")                                 # Method call  
    op_update_drt_price = Bytes("update_drt_price")                     # Method call
    op_buy_drt = Bytes("buy_drt")                                       # Method call
    op_append_drt = Bytes("add_data_contributor")                       # Method call
    op_claim_royalty = Bytes("claim_royalty_contributor")               # Method call
    op_box_store_transfer = Bytes("box_store_transfer")                 # Method call
    op_init_contract = Bytes("init_contract")                           # Method call
    op_drt_ownership_change = Bytes("drt_owner_change")                 # Method call
    op_drt_to_box = Bytes("drt_to_box")                                 # Method Call 
    op_con_ownership_change = Bytes("contributor_owner_change")         # Method Call

```

From the defined list of constants above, we develop the stateful smart contract using the approval `program.events` function.
```python
# Check the transaction type and execute the corresponding code
# 1. If smart contract does not exist it will trigger the initialisation sequence contained in the "init" variable.
# 2. An Optin transaction is simply approved.
# 3. If the transaction type is a NoOp transaction, i.e. an Application Call, then it checks the first argument of the call which must be equal to one of the method call variables:
# "op_create_drt", "op_update_data_package","op_update_drt_price", "op_box_store_transfer", "op_buy_drt", "op_claim_royalty", "op_append_drt","op_init_contract", "op_drt_ownership_change", "op_drt_to_box", "op_con_ownership_change".
    return program.event(
        init=Seq( 
            [
                Assert(
                    # Check if it's an application call
                    Txn.type_enum() == TxnType.ApplicationCall,
                    # Check the arguments length
                    Txn.application_args.length() == Int(0),
                    # Check the accounts length 
                    Txn.accounts.length() == Int(1),
                    ),                  
                # Store nautilus company wallet address 
                App.globalPut(global_enclave_address, Txn.accounts[1]), 
                # Initialise global variables
                App.globalPut(global_drt_counter, Int(0)),
                App.globalPut(global_drt_payment_row_average, Int(0)),
                App.globalPut(global_dataset_total_rows, Int(0)), 
                App.globalPut(global_total_fees, Int(0)),
                App.globalPut(global_data_package_hash, Bytes("")),
                #init variable
                App.globalPut(global_init, Int(0)),
                # Then approve.
                Approve(), 
            ]
        ),
        opt_in=Seq(
            Approve(),
        ),
        no_op=Seq(
            # Condition expression
            Cond( 
                [
                    Txn.application_args[0] == op_create_drt,
                    create_drt(),
                ],
                [
                    Txn.application_args[0] == op_update_drt_price,
                    update_drt_price(),
                ],
                [
                    Txn.application_args[0] == op_buy_drt,
                    buy_drt(),
                ],
                [
                    Txn.application_args[0] == op_append_drt,
                    redeem_append_drt(),
                ],
                [
                    Txn.application_args[0] == op_box_store_transfer,
                    contributor_to_box_and_transfer()
                ],
                [
                    Txn.application_args[0] == op_claim_royalty,
                    claim_royalty_contributor(Txn.sender(), Txn.assets[0])
                ],
                [
                    Txn.application_args[0] == op_init_contract,
                    init_contract()
                ],
                 [
                    Txn.application_args[0] == op_drt_ownership_change,
                    drt_ownership_change()
                ],
                [
                    Txn.application_args[0] == op_drt_to_box,
                    drt_to_box(Txn.assets[0])
                ],
                [
                    Txn.application_args[0] == op_con_ownership_change,
                    contributor_ownership_change()
                ],
               
                 
            ),
            Reject(),
        ),
    )
```
The initialise sequence takes in the enclaves account provided in the accounts array of the transaction and stores it in the global variable. It then initialises all the other global variables specified in the sequence of the "init" variable. All these variables are stored in the global state of the smart contract ( 2 Byte slices and 4 integers). The sequence also ensures, via the `Assert` function that the application call is correct, the length of the arguments is correct and the length of accounts is correct. Upon successful initialisation of the smart contract, an Application ID is returned from the network. This is the unique identifier of the smart contract. All the application calls directed to the smart contract are referenced by its Application ID. 

The NoOp application call uses a conditional statement to check which action the user wants to perform. The first argument of the application call found in `application_args` determines the action. The accepted values are "op_create_drt", "op_update_data_package","op_update_drt_price", "op_box_store_transfer", "op_buy_drt", "op_claim_royalty", "op_append_drt","op_init_contract". 
1. `op_create_drt` Can only be called by the smart contract creator, i.e. the data pool creator, and it is used to create a DRT.
2. `op_update_drt_price` This method is called by the smart contract creator when they want to update the price in Algos of a created DRT.
3. `op_buy_drt` This method is called by anyone when a user wants to purchase a DRT from the smart contract. 
4. `op_claim_royalty` This method only applies to all data contributors (including the data creator) who want to claim their individual fees owed to them for the sale of DRTs bought from the smart contract. To claim their fees, the contributor needs to hold the contributor token representing their data contribution in their account. 
5. `op_append_drt` This method is called in a group transaction from enclaves account when a user who has bought the Append DRT wants to redeem the drt in exchange for becoming a data contributor.  
6. `op_init_contract` This method is called during the smart contracts creation and the smart contracts functionality is paused until this function has successfully complete. 
7. "op_box_store_transfer" This method is called by the data contributor to claim their contributor token for the data contribution to the pool.
8. "op_drt_ownership_change" This method is called by the buyer of a DRT on the secondary market in order to change the registered owner of the DRT. 
9. "op_drt_to_box" This method is called in directly after a DRT has been created and is part of the DRT "creation" process. This method transfers the DRTs variables to box storage. 
10. "op_con_ownership_change" This method is called by the buyer of a contributor token on the secondary market in order to change the registered owner of the contributor. 

Note that all other undefined requests are rejected.

Before going through these 10 methods, first, let’s define the subroutines (inner functions) of the smart contract.

## 3. Subroutines

This sections explains the 16 subroutines that appear in the smart contract code. Subroutines are PyTeals way of building functions within a smart contract. Each subroutine plays a role in the 10 methods defined above. However, some functions are seen as helper functions to the 10 methods outlined above. There are 6 helper functions and 10 method functions. The 6 helper functions are detailed first followed by the 10 method functions.

To understand some of the functions below the distinction of "inner transactions" must be understood. On Algorand, any account can transact between any other account. For smart contracts to interact with other accounts on the network i.e. for them to send transactions to the network from inside their logic, they need to have an account address. Therefore, smart contracts have both an Application ID and an Application Account. When calling the smart contract to initiate its logic, you would call the application ID, however when sending the smart contract funds, you would send it to the application account. Furthermore, if a smart contract is to send an external account any funds they will sign the transaction with their application account and send the funds.
Therefore, inner transactions give the ability for smart contracts to issue a transaction from within their logic, i.e. sign a transaction to pay an account x amount of royalties, or sign a transaction to call another smart contract.

#### 
1. This helper subroutine performs standard checks on the transaction.
   ```python
   @Subroutine(TealType.none)
    def defaultTransactionChecks(txnId: Expr)
   ```
   
2. This helper subroutine sends payment to a specificed wallet address.
   ```python
   @Subroutine(TealType.none)
    def inner_sendPayment(receiver: Expr, amount: Expr)
   ```
3. This helper subroutine creates an an Algorand Standard Asset (ASA) which represents a Digital Right Token. 
    ```python
    @Subroutine(TealType.uint64)
    def inner_asset_create_txn(name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr,  note: Expr)
   ```
4. This helper subroutine transfers an asset from a the smart contract application to specified wallet address.
   ```python
   @Subroutine(TealType.none)
    def inner_asset_transfer_txn(
        asset_id: Expr,
        asset_amount: Expr,
        asset_receiver: Expr)
   ```
5. This helper subroutine computes the global variable used in the calculation of the a data contributors royalty fee. 
    ```python
    @Subroutine(TealType.uint64)
    def compute_global_drt_payment_row_average(g_n__1: Expr, l_n: Expr, v_n: Expr)
    ```
6. This helper subroutine computes the royalty fee of a data contributor in possession of a contributor token.
    ```python
    @Subroutine(TealType.uint64)
    def compute_royalty_box(acc: Expr)
    ```
7. This method subroutine is to store the new contributor token in the box storage and claim the contributor token. 
   ```python
   @Subroutine(TealType.none)
    def contributor_to_box_and_transfer()
   ```
8. This method subroutine starts the creation of a DRT. 
   ```python
   @Subroutine(TealType.none)
    def create_drt()
   ```
9. This method subroutine starts the method for adding a new data pool contributor form the redemption of the Append DRT asset.
   ```python
   @Subroutine(TealType.none)
    def redeem_append_drt():
   ```
10. This method subroutine updates the price of a DRT that is stored in the global variables.  
   ```python
   @Subroutine(TealType.none)
    def update_drt_price():
   ```
11. This method subroutine starts the method for a data contributor to claim their royalty fees.
    ```python
    @Subroutine(TealType.none)
    def claim_royalty_contributor(account: Expr, asset_id: Expr):
    ```
12. This method subroutine starts the method for a user wanting to purchase a DRT.
    ```python
    @Subroutine(TealType.none)
    def buy_drt()
    ```
13. This method subroutine is part of the initialisation of the smart contract.
    ```python
    @Subroutine(TealType.none)
    def init_contract():
    ```
14. This method subroutine is part of the create DRT process and it is used to store the DRT in box storage.
    ```python
    @Subroutine(TealType.none)
    def drt_to_box(asset_id: Expr):
    ```
15. This method subroutine is called when a DRT is sold in the secondary market and the buyer wants to register their ownership of the DRT.
    ```python
    @Subroutine(TealType.none)
    def drt_ownership_change():
    ```
16. This method subroutine is called when a Contributor token is sold in the secondary market and the buyer wants to register their ownership of the contributor.
    ```python
    @Subroutine(TealType.none)
    def contributor_ownership_change():
    ```


## 3.1 Helper Subroutine Functions
### 3.1.1 defaultTransactionChecks
This helper subroutine is used to perform some default checks on the incoming transactions. 
For a given transaction, it verifies that the `rekeyTo`, `closeRemainderTo`, and the `assetCloseTo` attributes are set equal to the zero address.
```python
 @Subroutine(TealType.none)
    def defaultTransactionChecks(txnId: Expr):
        
    # This subroutine is used to perform some default checks on the
    # incoming transactions.
    # For a given index of the transaction to check, it verifies that
    # the rekeyTo, closeRemainderTo, and the assetCloseTo attributes
    # are set equal to the zero address
    # :param Int txnId : Index of the transaction
    
        return Seq([
                Assert(txnId < Global.group_size()),
                Assert(Gtxn[txnId].rekey_to() == Global.zero_address()),
                Assert(Gtxn[txnId].close_remainder_to() == Global.zero_address()),
                Assert(Gtxn[txnId].asset_close_to() == Global.zero_address())
        ])
```
### 3.1.2 inner_sendPayment
This subroutine can be used to pay a wallet by submitting an inner transaction.
Check also the description of the subroutine in the code.
```python
 @Subroutine(TealType.none)
    def inner_sendPayment(receiver: Expr, amount: Expr):
    # """
    # This subroutine can be used to send payments from the smart
    # contract to other accounts using inner transactions
    # :param Addr receiver : The receiver of the payment
    # :param Int amount    : Amount to send in microalgos
    # """
        return Seq([
            InnerTxnBuilder.Begin(),
            InnerTxnBuilder.SetFields({
                TxnField.type_enum: TxnType.Payment,
                TxnField.amount: amount,
                TxnField.receiver: receiver,
            }),
            InnerTxnBuilder.Submit(),
        ])
```
### 3.1.3 inner_asset_create_txn
This subroutine is used during the creation of a DRT to submit, via an inner transaction, a newly configured DRT in the form of an ASA. This function returns the created ASAs ID. It is important to note that DRTs are whole and have zero decimals.
The DRTs Asset ID is returned from this subroutine.
```python
 @Subroutine(TealType.uint64)
    def inner_asset_create_txn(name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr):
        #convert to pyteal uint64
        btoi_amount = Btoi(amount)

        return Seq(      
            InnerTxnBuilder.Begin(),
            InnerTxnBuilder.SetFields( 
                {
                    TxnField.type_enum: TxnType.AssetConfig, #transaction type
                    TxnField.config_asset_total: btoi_amount,
                    TxnField.config_asset_decimals: Int(0),
                    TxnField.config_asset_unit_name: unit_name,
                    TxnField.config_asset_name: name,
                    TxnField.config_asset_url: asset_url,
                    TxnField.config_asset_metadata_hash: binHash,
                    TxnField.config_asset_manager: Global.current_application_address(),
                    TxnField.config_asset_reserve: Global.current_application_address(),
                    TxnField.note: note,
                }
            ),
            InnerTxnBuilder.Submit(), #finalise   
            Return (InnerTxn.created_asset_id()) #return asset id
        )

```
### 3.1.4 inner_asset_transfer_txn
This subroutine is used during the method of purchasing a DRT to transfer the DRT being sold from on the smart contract to the buyers account using an inner transaction.
```python
 @Subroutine(TealType.none)
    def inner_asset_transfer_txn(
        asset_id: Expr,
        asset_amount: Expr,
        asset_receiver: Expr):
  
        return Seq([
            InnerTxnBuilder.Begin(),
            InnerTxnBuilder.SetFields({
                TxnField.type_enum: TxnType.AssetTransfer,
                TxnField.xfer_asset: asset_id,
                TxnField.asset_amount: asset_amount,
                TxnField.asset_receiver: asset_receiver,
                }),
            InnerTxnBuilder.Submit()
        ])
```
### 3.1.5 compute_global_drt_payment_row_average
This helper subroutine computes the new average price of a row of data after more data has been contributed to the pool.
It essentially takes its current value stored in the global variable and adds it to the the incoming funds / incoming rows of data added. This global variable is added  The function returns the result. 
```python
@Subroutine(TealType.uint64)
    def compute_global_drt_payment_row_average(g_n__1: Expr, l_n: Expr, v_n: Expr):
        return Seq(
            Assert(
                g_n__1 == App.globalGet(global_drt_payment_row_average), 
            ),
            
            Return (Div(v_n,l_n) + g_n__1)
        )
```
### 3.1.6 compute_royalty_box
This helper subroutine computes the royalty fee for each data contributor when they initiate the claim fees method. The royalty fee is based on the amount of data contributed (measured in rows of data contributed) to the data pool. 
#### The method for calculating the fees 

$D_k$ = the kth dataset

$L_n$ = the total number of rows for all datasets at the point a DRT is issued and paid for = $sum(len(D_1), len(D_2), …, len(D_n))$

$g(1,n) = V_n / L_n + g(1,n-1)$, only update this when a DRT is paid for, V_n is the value of that DRT,  so it computes the price per row for the new DRT and adds that to the previous value of g(1)

$g(2,n)$ = just tracks the total number of rows for all datasets, updated the same time as g(1,n)

$l(1,k)$ = the value of g(1) when the data pool joins, updated also if D_k cashes out with the current value of g_1 at cash out.

$l(2,k)$ = the length in rows of this dataset

We store in the global variable `global_drt_payment_row_average` $g(1,n)$ the average payment per row, every time a DRT is purchased. When a data contributor adds data to the data pool, we capture the current value of `global_drt_payment_row_average` at the time of joining the pool and the length of rows contributed in the box storage of the smart contract, `local_g_drt_payment_row_average` $l(1,k)$ and `local_rows_contributed` $l(2,k)$, of the data contributor.

When a data owner wants to claim their fees and cash out, their payment is the length of their dataset times the average payment per row, minus the average payment per row when they joined.
Note: after the data contributor has claimed their fees, the `local_g_drt_payment_row_average` variable resets to the current global `global_drt_payment_row_average` at the time the fees have been successfully claimed. 

```python
    @Subroutine(TealType.uint64)
    def compute_royalty_box(asset: Expr):
        asset_id = asset
        
        l_size = ScratchVar()
        l_average = ScratchVar()
         
        g_average = App.globalGet(global_drt_payment_row_average)
        royalty_fee = ScratchVar()
        return Seq(
            contents := App.box_get(itoa(asset_id)),
            
            l_average.store(ExtractUint64(contents.value(), Int(0))),
            l_size.store(ExtractUint64(contents.value(), Int(8))),
            
            royalty_fee.store(l_size.load()*(g_average - l_average.load())),
            App.globalPut(Bytes("royalty_fee"),royalty_fee.load()),
            Return (royalty_fee.load())
        ) 
```
## 3.2 Subroutine Methods
### 3.2.1 Claim contributor token and store in box storage
This method makes use of the subroutine `contributor_to_box_and_transfer` to claim the newly created contributor token representing the most recent data contribution and store the tokens variables in the box storage of the smart contract. This subroutine ensures the default transaction checks contained in the `defaultTransactionChecks` function and that the sender of the transaction is the most recent data contributor, and that the right contributor token is being sent to the correct contributor address.
```python
 @Subroutine(TealType.none)
    def contributor_to_box_and_transfer():
        # store senders asset holdings of contributor token to check for opting in 
        contributorOptIn = AssetHolding.balance(Txn.sender(), App.globalGet(global_new_contributor))
        
        # grab contributor global details
        new_contributor_account = App.globalGet(global_new_contributor_address)
        new_contributor_asset = App.globalGet(global_new_contributor)
        new_contributor_variables = App.globalGet(global_new_contributor_variables)
        
        init = App.globalGet(global_init)
        return Seq(     
        #basic sanity checks
            defaultTransactionChecks(Int(0)),  # Perform default transaction checks
            program.check_rekey_zero(1),
            contributorOptIn,
            Assert(
                And(

                    # check the sender is equal to the account who sent the append drt and wants to be a contributor
                    Txn.sender() == new_contributor_account,
                    # check sender has opted in to contributor token
                    contributorOptIn.hasValue(),
                    # ensure contributor vareiables are not zero
                    new_contributor_account != Bytes(""),
                    # ensure contributor vareiables are not zero
                    new_contributor_asset != Int(0),
                    # ensure contributor vareiables are not zero
                    new_contributor_variables != Bytes(""),
                    # ensure asset references is the new_contributor_asset
                    Txn.assets[0] == new_contributor_asset,
                
                )
            ),
            # end initialisation if its the first contribution
            If(init == Int(0))
            .Then(
                App.globalPut(global_init, Int(1))
            ),
         
            # store asset in box storage with variables
            # by referencing the correct box name in the box array of the transaction and by only using
            # the global variable holding the asset ID, we inherently check that the correct
            # box reference is being used as the name for the box storage
            App.box_put(itoa(new_contributor_asset),new_contributor_variables),
            
            
            #transfer asset
            inner_asset_transfer_txn(Txn.assets[0], Int(1), Txn.sender()),
            
            #delete global variables
            App.globalDel(global_new_contributor),
            App.globalDel(global_new_contributor_address),
            App.globalDel(global_new_contributor_variables),
            
            Approve(),
        )
```
### 3.2.2 Create DRT Method
To create a DRT, there is a two step process. The first part of the process is to trigger the `create_drt` subroutine when smart contract creator adds the "create_drt" instruction to the first argument of the application call. The function performs a serious of checks to ensure the correct creation of a DRT. 
* default transaction checks
* ensures that the only the smart contract creator can create a DRT 
* there are the correct amount of arguments provided in the application call.
* ensures that the creator has contributed data, i.e. there is data to create a DRT from.

Following this, the function makes use of the `inner_asset_create_txn` to create the DRT (ASA), providing it with 5 arguments (DRT name, DRT unit name, supply, url of DRT, hash of binary ,note ). The asset ID of the DRT is captured from this function and is temporarily stored in the global variables of the smart contract. The information stored in the DRT global variables are the exchange rate and supply. These variables are stored in fixed length bytes ready to be transferred to the smart contracts box storage.

For this transaction, the exchange price, name of DRT, total supply to create, url of binary, and note are supplied in the application call arguments array. Finally the transaction increases the global counter of DRTs created.  

```python
@Subroutine(TealType.none)
    def create_drt():
        asset_id = ScratchVar()
        exchangeRate_supply=ScratchVar()
        
        init = App.globalGet(global_init)
        return Seq(
            #basic sanity checks
            defaultTransactionChecks(Int(0)),
            program.check_self(
                group_size=Int(1), #ensure 1 transaction
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    #ensure the transaction sender is the data_creator , i.e. the creator of the smart contract
                    Txn.sender() == Global.creator_address(),

                    #ensure there is atleast 2 arguments
                    Txn.application_args.length() == Int(7), # instruction, name, amount, url of binary, hash of binary, note, exchange price

                    
                    init != Int(0),
                )
            ),
            #create drt and record asset id
            #name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr
            asset_id.store(inner_asset_create_txn(Txn.application_args[1],DRT_UNIT_NAME ,Txn.application_args[2], Txn.application_args[3] ,Txn.application_args[4], Txn.application_args[5])),
            #store DRT price in contract alongside asset id in globals
            exchangeRate_supply.store(Concat(Txn.application_args[6],Txn.application_args[2])),
            #incremement counter
            App.globalPut(global_drt_counter, App.globalGet(global_drt_counter) + Int(1)),
            
            App.globalPut(itoa(asset_id.load()), exchangeRate_supply.load()),
            
            Approve()
        )
```
### 3.2.3 Redeeem Append DRT Method
To redeem an Append DRT involves a two step process. The first part of the process is to trigger the `redeem_append_drt` subroutine when the argument "add_data_contributor" is added to the second transaction in a group transaction sent from the enclaves account. 
The purpose of this method is instruct the smart contract to add a data contributor. To be added as a data contributor, a user must purchase the Append DRT and redeem it. To redeem the Append DRT means to transfer the Append DRT asset back to the smart contracts account. 
Before a user can begin to redeem the Append DRT and be added as a data contributor the user is to currently own an Append DRT purchased from the same smart contract.

For this function to successfully add a data contributor, a group transaction is created. The group transaction consists of:
1. Txn 1: an asset transfer transaction of the Append DRT asset from the contributors account to the smart contracts account
2. Txn: an application call to the smart contract from the enclaves account instructing that the additional data has been validated and verified inside the enclave and the smart contract can add the sender (redeemer) of the append DRT asset as a data contributor.

The function performs a serious of checks to ensure a data contributor is correctly added:
* default transaction checks for both transactions
* checks there is not a pending contributor token to claim. 
* checks the first transaction is a transfer transaction and that the asset transferred is the append DRT asset for this smart contract
* checks the sender of the second transaction is the enclaves account
* checks the new hash of the data is not equal to the previous hash and is not zero
* checks the sender of the first transaction is the same account that is referenced in the second transaction from the enclave. 

Upon successfully approving the above checks, the following happens:
1. the current global `global_drt_payment_row_average` variable is stored in a global variable.
2. the length of rows contributed to the data pool is stored as a global variable. 
3. the total length of the data pool rows is updated to include the new length of data rows added. 
4. the address of the data contributor is stored in a global variable.
5. the new hash of the data package is updated.

```python
@Subroutine(TealType.none)
    def redeem_append_drt():
        contrib_id = ScratchVar()  
        #added account
        contributor_account = Txn.accounts[1],
        #store asset id of append drt
        appendID = Gtxn[0].xfer_asset()
        #store rows of data to append
        new_rows = Btoi(Txn.application_args[1])
        #store the new data hash
        new_hash = Txn.application_args[2]
        # store approval
        approved = Btoi(Txn.application_args[3])
        
        contributor_variables_1 = App.globalGet(global_new_contributor_variables)
        contributor_variables_2 = App.globalGet(global_new_contributor_address)
        contributor_variables_3 = App.globalGet(global_new_contributor_address)
        
        init = App.globalGet(global_init)
        
        return Seq(
             #basic sanity checks
            defaultTransactionChecks(Int(0)),  # Perform default transaction checks
            defaultTransactionChecks(Int(1)), # Perform default transaction checks
            program.check_rekey_zero(1),
       
            Assert(
                And(
                    #check group size
                    Global.group_size() == Int(2),
                    #check the attached account is equal to the account who sent the append drt
                    Txn.accounts[1] == Gtxn[0].sender(),
                    #check the attached asset is equal to the contributor token
                    # Txn.assets[0] == App.globalGet(global_contributor_asset_id),
                    #check the sender of this transaction is the enclaves accounts
                    Txn.sender() == App.globalGet(global_enclave_address),
                    #check the first transaction was an asset transfer
                    Gtxn[0].type_enum() == TxnType.AssetTransfer,
                    #check the receiver of the asset transfer was the smart contract
                    Global.current_application_address() == Gtxn[0].asset_receiver(), # check the reciever of the asset transfer is the smart cotnract
                    #check the asset is the append drt
                    appendID == App.globalGet(global_append_asset_id),
                    #ensure hashes are not the same
                    new_hash != App.globalGet(global_data_package_hash),
                    #ensure new hash not nothing
                    new_hash != Bytes(""),
                    #ensure approved
                    approved == Int(1),
                    #ensure asset amount is equal to 1
                    Gtxn[0].asset_amount() == Int(1),
                    #ensure there is not a pending contributor token to transfer
                    contributor_variables_1 == Int(0),
                    contributor_variables_2 == Int(0),
                    contributor_variables_3 == Int(0),
                    
                    init != Int(0),
                )
            ),
            #create contributor token
            #store smart contract ID in asset URL field
            #name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr
            contrib_id.store(inner_asset_create_txn(Bytes("Contributor"),Bytes("CONTRIB") ,Bytes("1"),itoa(Global.current_application_id()), DEFAULT_HASH, DEFAULT_NOTE)), #use scratch variable to store asset id of contributor token
         
            # store newly created asset ID, address, variables in global variables
            App.globalPut(global_new_contributor, contrib_id.load()),
            App.globalPut(global_new_contributor_address,Txn.accounts[1]),
            App.globalPut(global_new_contributor_variables, Concat(Itob(App.globalGet(global_drt_payment_row_average)),Itob(Btoi(Txn.application_args[1])),Txn.accounts[1] )),

            #update global hash 
            App.globalPut(global_data_package_hash, new_hash),
            #update global row counter
            App.globalPut(global_dataset_total_rows, (new_rows + App.globalGet(global_dataset_total_rows))),

            Approve(),
        )
```

### 3.2.4 Update DRT Price Method
This metho triggers the `update_drt_price` subroutine when smart contract creator adds the "update_drt_price" instruction to the first argument of the application call.
Note: 3000000 microAlgos == 3 Algos. 

The function performs a serious of checks to ensure a DRT exchange price is correctly updated:
* default transaction checks
* ensures that the only the smart contract creator can call this function
* the DRT exists by looking up the the unique reference of the DRT asset ID concatenated with the smart contracts address in the smart contracts box storage. 
* Ensures that the new price is above the minimum price of 1 Algo (=1000000 microAlgos).

Following this, the function updates the price of the specified DRT.

The DRT is stored in the box storage with the following format:
```json
{
 "<Asset_ID+SmartContractAddress>":"3000000,Total_Supply"
}
``` 

```python
@Subroutine(TealType.none)
    def update_drt_price():
        btoi_rate = Btoi(Txn.application_args[1])
        drt_box_name = Concat(Itob(Txn.assets[0]),Global.current_application_address())
        
        init = App.globalGet(global_init)
        return Seq(
            #basic sanity checks
            defaultTransactionChecks(Int(0)),
            program.check_self(
                group_size=Int(1), #require the fee of this input transaction to cover the fee of the inner tranaction
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    #ensure the transaction sender is the nautilus wallet address
                    Txn.sender() == Global.creator_address(),
                    #ensure price is at least 1 Algo = 1000000 micro algos
                    btoi_rate >= Int(1000000),
                    init != Int(0),
                )
            ),
            #change current exchange rate 
            App.box_replace(drt_box_name, Int(0), Itob(btoi_rate)),

            Approve(),
        )
```
### 3.2.5 Buy DRT Method
This method is triggers the `buy_drt` subroutine when smart contract creator adds the "buy_drt" instruction to the first argument of the application call.  
This method requires the buyer of the DRT to have opted into the asset they want to purchase.
Calling this method makes use of [atomic transfers](https://developer.algorand.org/docs/get-details/atomic_transfers/#:~:text=On%20Algorand%2C%20atomic%20transfers%20are,are%20implemented%20on%20other%20blockchains.) in algorand through a single group transaction containing the following 2 transactions:
1. The first one is a NoOp application call with 5 arguments: the “buy_drt” argument, the amount of the DRT to buy, and the asset id of the DRT, the box storage key of the DRT, and the new box storage key for the future owner of the DRT.
2. The second transaction is a payment (that pays the full price of the DRT). The receiver is the contract itself.

The function performs a serious of checks to ensure a DRT is correctly bought:
* default transaction checks for both transactions
* check there are two transactions in a single group transaction
* checks the second transaction is a payment transaction
* ensures that the DRT exists by looking up the box storage Key of the DRT
* checks the correct amount is paid by multiplying the exchange rate by the amount of DRTs bought
* checks the payment transaction receiver is the smart contract
* check the user has opted into the DRT they want to purchase
* check there is enough supply of the DRT being purchased
* check that the sender of the first transaction is the same sender of the second transaction

Following this, the function computes the new global `global_drt_payment_row_average` and stores it. It also updates the current value of fees stored in the global variable `global_total_fees`. 
The `inner_asset_transfer_txn` function is triggered to transfer the purchased DRT(s) to the transaction sender.
The smart contract then decreases the supply of the DRTs registered under the ownership of the smart contract by the amount of DRTs bought. Finally the smart contract registers the ownership of the newly purchased DRT in the box storage along with how many DRTs were bought. The box storage schema for DRTs looks as follows: 
```json
{
 "<Asset_ID+SmartContractAddress>":"ExchangeRate,Total_Supply",
 "<Asset_ID+NewOwnerAddress>":"Total_Supply"
}
``` 
  
```python
@Subroutine(TealType.none)
    def buy_drt():
        assetToBuy = Gtxn[0].assets[0]
        paymentAmount = Gtxn[1].amount()

        buyerOptIn = AssetHolding.balance(Gtxn[0].sender(), assetToBuy)
        g_n = compute_global_drt_payment_row_average(App.globalGet(global_drt_payment_row_average), App.globalGet(global_dataset_total_rows) , paymentAmount)
        
        drt_box_name = Concat(Itob(assetToBuy),Global.current_application_address())
        supply = ScratchVar()
        exchange_rate = ScratchVar()
        new_supply = ScratchVar()
        
        #new owner box details
        new_owner_box_name = Concat(Itob(assetToBuy),Gtxn[0].sender())
        new_owner_box_variables = ScratchVar()
        
        init = App.globalGet(global_init)
        return Seq(
            #gather box variables
            box_contents := App.box_get(drt_box_name), 
            exchange_rate.store(ExtractUint64(box_contents.value(),Int(0))),
            supply.store(ExtractUint64(box_contents.value(),Int(8))),

            defaultTransactionChecks(Int(0)),  # Perform default transaction checks
            defaultTransactionChecks(Int(1)), # Perform default transaction checks
            buyerOptIn,
    
            #basic sanity checks
            program.check_self(
                group_size=Int(2), #ensure 2 transaction
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    Gtxn[1].type_enum() == TxnType.Payment,
                    box_contents.hasValue(), # Check drt exists
                    paymentAmount == (exchange_rate.load()*Btoi(Gtxn[0].application_args[1])), # Check amount to be paid is correct (exchange rate * how many)
                    Global.current_application_address() == Gtxn[1].receiver(), # check the reciever of the payment (2nd transaction) is the app
                    buyerOptIn.hasValue(), #ensure the user has opted in to asset
                    supply.load() >= Btoi(Gtxn[0].application_args[1]), #ensure there is enough supply
                    Gtxn[0].application_args.length() == Int(2),   #ensure there is atleast 2 arguments
                    Gtxn[0].sender() == Gtxn[1].sender(),
 
                    init == Int(1),
                )
            ),
            #store it 
            App.globalPut(global_drt_payment_row_average, g_n),
            App.globalPut(global_total_fees, (paymentAmount + App.globalGet(global_total_fees))),
            
            #change current supply of previous owner
            new_supply.store(supply.load() - Btoi(Gtxn[0].application_args[1])),
            #update existing supply of previous owner
            App.box_replace(drt_box_name, Int(8), Itob(new_supply.load())),                
                             
            #then register new ownership in box storage, only supply is stored
            new_owner_box_variables.store(Btoi(Gtxn[0].application_args[1])),
            App.box_put(new_owner_box_name, Itob(new_owner_box_variables.load())),
            
             # if the above checks out, transfer asset
            inner_asset_transfer_txn(assetToBuy, Btoi(Gtxn[0].application_args[1]), Gtxn[0].sender()),
            
            Approve(),
        )

```
### 3.2.6 Claim Fees Method
This method is triggers the `claim_royalty_contributor` subroutine when a smart contract creator adds the "claim_royalty_contributor" instruction to the first argument of the application call.  
This method requires that a user has been successfully added as a data contributor. The contributor asset ID is added in the foreign-assets array of the application call arguments.

The function performs a serious of checks to ensure the correct royalty fees are paid to the correct data contributor.
* default transaction checks for both transactions
* ensures that the provided asset ID is the same asset ID stored in box storage.
* check the application caller owns the data contributor token
* checks the correct length of the application call arguments
* computes the royalty fee and checks that it is greater than zero
* checks the computed royalty fee is less than the current total fees recorded in the global `global_total_fees` variable

Following this, the function triggers the `inner_sendpayment` function to send payment from the smart contract to the royalty fee receiver. The variables `local_g_drt_payment_row_average` of the contributor token are reset to the current value of the global `global_drt_payment_row_average` and the global `global_total_fees` is updated by subtracting the royalty fee payment amount. 

```python
 @Subroutine(TealType.none)
    def claim_royalty_contributor(account: Expr, asset_id: Expr):
        accountAssetBalance = AssetHolding.balance(account, asset_id)
        royalty_fee = compute_royalty_box(asset_id)
        fees_change = ScratchVar()
        
        init = App.globalGet(global_init)
        return Seq(
            accountAssetBalance,
            #basic santiy checks
            defaultTransactionChecks(Int(0)),
            program.check_self(
                group_size=Int(1), #ensure 1 transaction
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    #check that the recevier of the token has opted in and has a balance of 1 contributor token
                    accountAssetBalance.hasValue(),
                    accountAssetBalance.value() == Int(1),
                    #ensure the correct amount of arguments
                    Txn.application_args.length() == Int(1), 
                    #ensure royalty fee is greater than zero
                    royalty_fee > Int(0),
                    #ensure royalty fee is less than or equal to the total
                    App.globalGet(global_total_fees) >= royalty_fee,
                    
                    init != Int(0),
                )
            ),
            fees_change.store(royalty_fee),
            #transfer the amount
            inner_sendPayment(Txn.sender(), royalty_fee),
            #reset the box variables for contributor token ( as if the user has just conrtibuted )
            App.box_replace(itoa(asset_id), Int(0), Itob(App.globalGet(global_drt_payment_row_average))),
            #minus fee payout from total fees collected
            App.globalPut(global_total_fees, (App.globalGet(global_total_fees) - fees_change.load())),
    
            Approve(),
        ) 
```
### 3.2.7 Init Contract Method
This method is triggers the `init_contract` subroutine when a smart contract creator adds the "init_contract" instruction to the first argument of the application call.  
The required arguments for this call include 
- Amount of data rows initially contributed by the data pool creator
- Hash of the data
- Name of the Append DRT
- Unit name of the Append DRT
- Price of the Append DRT

The function performs a serious of checks to ensure the correct initialisation of the smart contract.
* default transaction checks for both transactions
* ensures that there is not a pre-existing append DRT.
* check the application caller is the enclave
* checks the correct length of the application call arguments
* computes there is no pending contributor token to claim
* checks the hash is not zero and that the amount of data contributed is not zero

Following this, the function triggers the `inner_asset_create_txn` function to create the append DRT and the contributor token representing the initial contribution for the smart contract creator to claim. The global hash and rows of data variables are updated. 

```python
@Subroutine(TealType.none)
    def init_contract():
        append_id = ScratchVar()
        append_exist = App.globalGet(global_append_asset_id)
        
        contrib_id = ScratchVar()
        
        init_rows = Btoi(Txn.application_args[1]) #store rows of data to append
        new_hash = Txn.application_args[2] #store the new data hash
        added_account = Txn.accounts[1] #store creators account to be added as a contributor
        
        contributor_variables_1 = App.globalGet(global_new_contributor_variables)
        contributor_variables_2 = App.globalGet(global_new_contributor_address)
        contributor_variables_3 = App.globalGet(global_new_contributor_address)
        
        init = App.globalGet(global_init)
        return Seq(
            #basic sanity checks
            defaultTransactionChecks(Int(0)),
            program.check_self(
                group_size=Int(1), 
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    Txn.sender() == App.globalGet(global_enclave_address), #ensure transaction sender is the smart contract creator
                    append_exist == Int(0),  #ensure there is not already append DRT created
                
                    # ensure hashes are not the same
                    new_hash != App.globalGet(global_data_package_hash),
                    #ensure new hash not nothing
                    new_hash != Bytes(""),
                    #ensure added account is creators address
                    added_account == Global.creator_address(),
                    #ensure rows added is not zero
                    init_rows != Int(0),
                    
                    #ensure there is not a pending contributor token to transfer
                    contributor_variables_1 == Int(0),
                    contributor_variables_2 == Int(0),
                    contributor_variables_3 == Int(0),
                    
                    init == Int(0),
                )
            ),
            #create append DRT
            #name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr
            append_id.store(inner_asset_create_txn(Txn.application_args[3],Txn.application_args[4] ,Txn.application_args[5], DEFAULT_URL , DEFAULT_HASH, DEFAULT_NOTE)), #use scratch variable to store asset id of contributor token
            #store price - int(1000000) = 1 Algo
            App.globalPut(itoa(append_id.load()),Int(1000000)),
            #store asset id in global variable
            App.globalPut(global_append_asset_id,append_id.load()),
            
            #create contributor token
            #store smart contract ID in asset URL field
            #name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr
            contrib_id.store(inner_asset_create_txn(Bytes("Contributor"),Bytes("CONTRIB") ,Bytes("1"),itoa(Global.current_application_id()), DEFAULT_HASH, DEFAULT_NOTE)), #use scratch variable to store asset id of contributor token
            
            # store newly created asset ID, address, variables in global variables
            App.globalPut(global_new_contributor, contrib_id.load()),
            App.globalPut(global_new_contributor_address,Txn.accounts[1]),
           
           #test and register added account as owner
            App.globalPut(global_new_contributor_variables, Concat(Itob(App.globalGet(global_drt_payment_row_average)),Itob(Btoi(Txn.application_args[1])), added_account)),

           
            #update global hash 
            App.globalPut(global_data_package_hash, new_hash),
            #update global row counter
            App.globalPut(global_dataset_total_rows, (init_rows + App.globalGet(global_dataset_total_rows))),

            
            Approve(),
        )
```
### 3.2.8 DRT to box storage method
This is the second part in the process for the creation of a DRT. The method triggers the `drt_to_box` subroutine when a smart contract creator adds the "drt_to_box" instruction to the first argument of the application call.  
This method requires that a DRT has recently been created by the smart contract creator. 

The function performs a serious of checks to ensure the correct royalty fees are paid to the correct data contributor.
* default transaction checks for both transactions
* ensures that the provided asset ID is the same asset ID temporarily stored in the global variables.
* check the application caller is the smart contract creator
* checks the supply and the exchange rate of the DRT is not zero
* checks tDRT exists in the account of the smart contract

Following this, the function transfers the DRTs variables into the box storage of the smart contract. The name of the box is unique and is the concatenation of the assetID and the smart contract address. Finally the temporary global variables holding the DRTs data are deleted. 

```python
  @Subroutine(TealType.none)
    def drt_to_box(asset_id: Expr):
        
        drt_variables = App.globalGet(itoa(asset_id))
        supply = ExtractUint64(drt_variables,Int(8))
        exchange_rate = ExtractUint64(drt_variables,Int(0))
        drt_exists_in_account = AssetHolding.balance(Global.current_application_address(), asset_id)
        drt_box_name = Concat(Itob(Txn.assets[0]),Global.current_application_address())
        
        init = App.globalGet(global_init)
        return Seq(     
        drt_exists_in_account,
        #basic sanity checks
            defaultTransactionChecks(Int(0)),  # Perform default transaction checks
            program.check_rekey_zero(1),
            Assert(
                And(
                    #check the sender is equal to the account who sent the append drt and wants to be a contributor
                    Txn.sender() == Global.creator_address(),
                    #ensure drt was properly created
                    supply != Int(0),
                    exchange_rate != Int(0),
                    drt_exists_in_account.value() == supply,

                    init == Int(1),
                )
            ),
            
            App.box_put(drt_box_name, drt_variables),
            
            App.globalDel(itoa(asset_id)),
            Approve()
        )

```
### 3.2.9 Change Ownership of DRT method
This method triggers the `drt_ownership_change` subroutine when a smart contract creator adds the "drt_owner_change" instruction to the first argument of the application call. The purpose of this method is to create a new registered owner of a DRT that is bought and traded on the secondary market. This application call falls part of a group transaction to ensure the registered owner of the new DRT is correct. 
The group transaction consists of 4 transactions:
1. An asset transfer instruction to transfer the asset from the current owner to the buyer
2. A payment transaction to pay the agreed price of the DRT from the buyer to the current owner
3. A payment transaction from the buyer to the smart contract to account for the royalty fees of registering their ownership of the DRT
4. An application call to the smart contract from the buyer to register the new ownership of the DRT. 

This method will only be triggered if the previous 3 transactions are successful. This ensures that we can keep track of DRTs traded on the secondary market.

The function performs a serious of checks to ensure the new owner is registered correctly.
* default transaction checks for both transactions
* ensures that the seller of the DRT is currently registered in the box storage of the smart contract
* check the application caller is the buyer of the asset
* checks the application caller has paid the right amount of fees to the smart contract (5% of traded price)

Following this, the function changes the current supply of the seller and creates a new registration of the new DRT owner in the box storage along with how many of the DRTs were bought. 

```python
  @Subroutine(TealType.none)
    def drt_ownership_change():
        #transaction 1 transfer asset values
        assetTraded = Gtxn[0].xfer_asset() #asset id
        assetReceiver = Gtxn[0].asset_receiver() #account_encalve
        assetSender = Gtxn[0].sender() #account_2
        asset_creator = AssetParam.creator(Gtxn[0].xfer_asset()) #account_app
        assetAmountBought = Gtxn[0].asset_amount() #asset amount
        
        #transaction 2 payment values
        paymentAmount = Gtxn[1].amount() #traded amount
        paymentReceiver = Gtxn[1].receiver() # account_2
        paymentSender = Gtxn[1].sender() #account_enclave
        
        #trnasction 3 fees values 
        ownershipFees = Gtxn[2].amount() # 5% of paymentAMount
        feesReceiver = Gtxn[2].receiver() # Account_app
        feesSender = Gtxn[2].sender() #account_enclave
        
        #transaction 4 drt ownership change values
        newOwner = Gtxn[3].sender() #account_enclave
        asset_id = Gtxn[3].assets[0] # asset_id

        current_drt_box_name = Concat(Itob(assetTraded), Gtxn[0].sender()) #assetid + account_2
        current_owner_supply = ScratchVar()
        current_owner_new_supply = ScratchVar()
        new_owner_box_name = Concat(Itob(assetTraded), Gtxn[3].sender())

        
        init = App.globalGet(global_init)
        return Seq(
            #this function checks that the current DRT exists and that the sender of the DRT is the owner
            current_drt_variables := App.box_get(current_drt_box_name),
            current_owner_supply.store(ExtractUint64(current_drt_variables.value(),Int(0))),
            asset_creator,
            #basic santiy checks
            defaultTransactionChecks(Int(0)),
            program.check_self(
                group_size=Int(4), #ensure 1 transaction
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    # check assett traded is the same asset to update
                    assetTraded == asset_id,
                    # check new owner is equal to asset receiver
                    newOwner == assetReceiver,
                    # check the asset sender is equal to the payment receiver
                    assetSender == paymentReceiver,
                    #chek the payment sender is equal to the asset receiver
                    paymentSender == assetReceiver,
                    # fees sender is equal to the asset receiver
                    feesSender == newOwner,
                    # fees receiver is equal to the smart contract global address
                    feesReceiver == Global.current_application_address(),
                    #check the asset being sent's creator is the application address
                    asset_creator.value() == Global.current_application_address(),
                    # check that they are paying 5% of traded value to smart contract
                    ownershipFees == Div(paymentAmount*Int(5),Int(100)),
   
                    init != Int(0),
                )
            ),
            
            #change current supply of previous owner
            current_owner_new_supply.store(current_owner_supply.load() - assetAmountBought),
            #update existing supply of previous owner
            App.box_replace(current_drt_box_name, Int(0), Itob(current_owner_new_supply.load())),                
                             
            #then register new ownership in box storage
            App.box_put(new_owner_box_name, Itob(assetAmountBought)),
            
            # add fee payout from total fees collected
            App.globalPut(global_total_fees, (App.globalGet(global_total_fees) + ownershipFees)),
    
            Approve(),
        )  
```
### 3.2.10 Contributor Ownership Change method
This method triggers the `contributor_ownership_change` subroutine when a smart contract creator adds the "contributor_owner_change" instruction to the first argument of the application call. The purpose of this method is to update the current registered owner of the contributor token to the new buyer of the contributor token that has been traded on the secondary market. 
This application call follow the same steps as the "Change Ownership DRT method", and falls part of a group transaction to ensure the correct registration of the new owner of the contributor token. 
The group transaction consists of 4 transactions:
1. An asset transfer instruction to transfer the token from the current owner to the buyer
2. A payment transaction to pay the agreed price of the contributor from the buyer to the current owner
3. A payment transaction from the buyer to the smart contract to account for the royalty fees of registering their ownership of the contributor token
4. An application call to the smart contract from the buyer to register the new ownership of the contributor. 

This method will only be triggered if the previous 3 transactions are successful. This ensures that we can keep track of contributor tokens traded on the secondary market.

The function performs a serious of checks to ensure the new owner is registered correctly.
* default transaction checks for both transactions
* ensures that the seller of the contributor is currently registered as the owner in the box storage of the smart contract
* check the application caller is the buyer of the asset
* checks the application caller has paid the right amount of fees to the smart contract (5% of traded price)

Following this, the function replaces the sellers address as the owner of the contributor token to the buyers address in the box storage. 

```python
  @Subroutine(TealType.none)
    def contributor_ownership_change():
        #transaction 1 transfer asset values
        contributorTraded = Gtxn[0].xfer_asset() #asset id
        contributorReceiver = Gtxn[0].asset_receiver() #account_encalve
        contributorSender = Gtxn[0].sender() #account_2
        contributor_creator = AssetParam.creator(Gtxn[0].xfer_asset()) #account_app
        contributorAmountBought = Gtxn[0].asset_amount() #asset amount
        
        #transaction 2 payment values
        paymentAmount = Gtxn[1].amount() #traded amount
        paymentReceiver = Gtxn[1].receiver() # account_2
        paymentSender = Gtxn[1].sender() #account_enclave
        
        #trnasction 3 fees values 
        ownershipFees = Gtxn[2].amount() # 5% of paymentAMount
        feesReceiver = Gtxn[2].receiver() # Account_app
        feesSender = Gtxn[2].sender() #account_enclave
        
        #transaction 4 drt ownership change values
        newContributor = Gtxn[3].sender() #account_enclave
        contributor_id = Gtxn[3].assets[0] # asset_id

        contributor_box_name = itoa(contributorTraded) #assetid + account_2
        contributor_owner = ScratchVar()
        init = App.globalGet(global_init)
        return Seq(
            #this function checks that the current contributor token exists
            contributor_owner.store(App.box_extract(contributor_box_name, Int(16), Int(32))),
            contributor_creator,
            #basic santiy checks
            defaultTransactionChecks(Int(0)),
            program.check_rekey_zero(1),
            Assert(
                And(
                    # check contributort traded is the same contributor to update
                    contributorTraded == contributor_id,
                    # check new owner is equal to contributor receiver
                    newContributor == contributorReceiver,
                    # check the contributor sender is equal to the payment receiver
                    contributorSender == paymentReceiver,
                    # #chek the payment sender is equal to the contributor receiver
                    paymentSender == contributorReceiver,
                    # # fees sender is equal to the contributor receiver
                    feesSender == newContributor,
                    # # fees receiver is equal to the smart contract global address
                    feesReceiver == Global.current_application_address(),
                    #check the contributor being sent's creator is the application address
                    contributor_creator.value() == Global.current_application_address(),
                    # check that they are paying 5% of traded value to smart contract
                    ownershipFees == Div(paymentAmount*Int(5),Int(100)),
                    
                    #current contributor owner equals to asset sender
                    contributor_owner.load() == contributorSender,
   
                    init != Int(0),
                )
            ),
            
            App.globalPut(Bytes("contributor_ID"),  Gtxn[0].xfer_asset()),
        
            #update existing contrinutor owner with new owner
            App.box_replace(contributor_box_name, Int(16), newContributor),    
            
            App.globalPut(Bytes("new_contributor"), App.box_extract(contributor_box_name, Int(16), Int(32))),    
            
            # add fee payout from total fees collected
            App.globalPut(global_total_fees, (App.globalGet(global_total_fees) + ownershipFees)),
    
            Approve(),
        )  
```


