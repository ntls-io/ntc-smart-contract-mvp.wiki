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

```

From the defined list of constants above, we develop the stateful smart contract using the approval `program.events` function.
```python
# Check the transaction type and execute the corresponding code
# 1. If smart contract does not exist it will trigger the initialisation sequence contained in the "init" variable.
# 2. An Optin transaction is simply approved.
# 3. If the transaction type is a NoOp transaction, i.e. an Application Call, then it checks the first argument of the call which must be equal to one of the method call variables:
# "op_create_drt", "op_update_data_package","op_update_drt_price", "op_box_store_transfer", "op_buy_drt", "op_claim_royalty", "op_append_drt","op_init_contract"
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
                 
            ),
            Reject(),
        ),
    )
```
The initialise sequence takes in the enclaves account provided in the accounts array of the transaction and stores it in the global variable. It then initialises all the other global variables specified in the sequence of the "init" variable. All these variables are stored in the global state of the smart contract ( 2 Byte slices and 4 integers). The sequence also ensures, via the `Assert` function that the application call is correct, the length of the arguments is correct and the length of accounts is correct. Upon successful initialisation of the smart contract, an Application ID is returned from the network. This is the unique identifier of the smart contract. All the application calls directed to the smart contract are referenced by its Application ID. 

The NoOp application call uses a conditional statement to check which action the user wants to perform. The first argument of the application call found in `application_args` determines the action. The accepted values are "op_create_drt", "op_update_data_package","op_update_drt_price", "op_box_store_transfer", "op_buy_drt", "op_claim_royalty", "op_append_drt","op_init_contract". 
1. `op_create_drt` Can only be called by the smart contract creator, i.e. the data pool creator, and it is used to create a DRT.
2. `op_update_data_package` Can only be called by the enclave and it is used to updated the hash of the data pool. 
3. `op_update_drt_price` This method is called by the smart contract creator when they want to update the price in Algos of a created DRT.
4. `op_buy_drt` This method is called by anyone when a user wants to purchase a DRT from the smart contract. 
5. `op_claim_royalty` This method only applies to all data contributors (including the data creator) who want to claim their individual fees owed to them for the sale of DRTs bought from the smart contract. To claim their fees, the contributor needs to hold the contributor token representing their data contribution in their account. 
6. `op_append_drt` This method is called in a group transaction from enclaves account when a user who has bought the Append DRT wants to redeem the drt in exchange for becoming a data contributor.  
7. `op_init_contract` This method is called during the smart contracts creation and the smart contracts functionality is paused until this function has successfully complete. 
8. "op_box_store_transfer" This method is called by the data contributor to claim their contributor token for the data contribution to the pool. 

Note that all other undefined requests are rejected.

Before going through these 8 methods, first, let’s define the subroutines (inner functions) of the smart contract.

## 3. Subroutines

This sections explains the 13 subroutines that appear in the smart contract code. Subroutines are PyTeals way of building functions within a smart contract. Each subroutine plays a role in the 8 methods defined above. However, some functions are seen as helper functions to the 8 methods outlined above. There are 6 helper functions and 7 method functions. The 6 helper functions are detailed first followed by the 7 method functions.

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
### 3.1.6 compute_royalty_fee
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
        # l_size = App.localGet(acc, local_rows_contributed)
        # l_average = App.localGet(acc, local_g_drt_payment_row_average)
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
        #store senders asset holdings of contributor token to check for opting in 
        contributorOptIn = AssetHolding.balance(Txn.sender(), App.globalGet(global_new_contributor))
        
        #grab contributor global details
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

                    #check the sender is equal to the account who sent the append drt and wants to be a contributor
                    Txn.sender() == new_contributor_account,
                    #check sender has opted in to contributor token
                    contributorOptIn.hasValue(),
                    #ensure contributor vareiables are not zero
                    new_contributor_account != Bytes(""),
                    #ensure contributor vareiables are not zero
                    new_contributor_asset != Int(0),
                    #ensure contributor vareiables are not zero
                    new_contributor_variables != Bytes(""),
                    #ensure asset references is the new_contributor_asset
                    Txn.assets[0] == new_contributor_asset,
                
                )
            ),
            #end initialisation if its the first contribution
            If(init == Int(0))
            .Then(
                App.globalPut(global_init, Int(1))
            ),
         
            #store asset in box storage with variables
            #by referencing the correct box name in the box array of the transaction and by only using
            # the global variable holding the asset ID, we inherently check that the correct
            # box reference is being used as the name for the box storage
            App.box_put(itoa(new_contributor_asset),new_contributor_variables ),
            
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
This method is triggers the `create_drt` subroutine when smart contract creator adds the "create_drt" instruction to the first argument of the application call. The function performs a serious of checks to ensure the correct creation of a DRT. 
* default transaction checks
* ensures that the only the smart contract creator can create a DRT
* there are less than 50 DRTs created 
* there are the correct amount of arguments provided in the application call.
* ensures that the creator has contributed data, i.e. there is data to create a DRT from.

Following this, the function makes use of the `inner_asset_create_txn` to create the DRT (ASA), providing it with 5 arguments (DRT name, DRT unit name, supply, url of DRT, hash of binary ,note ). The asset ID of the DRT is captured from this function and stored in the global variable of the smart contract. This is done to keep a record of the exchange price in Algos for the newly created DRT. The exchange price, name of DRT, total supply to create, url of binary, and note are supplied in the application call arguments array. Finally the transaction increases the global counter of DRTs created.  

```python
@Subroutine(TealType.none)
    def create_drt():
        asset_id = ScratchVar()
        exchange_rate=ScratchVar()
        creator_times_contributed = App.localGet(Txn.sender(),local_no_times_contributed)
        return Seq(
            #basic sanity checks
            defaultTransactionChecks(Int(0)),
            # program.check_self(
            #     group_size=Int(1), #ensure 1 transaction
            #     group_index=Int(0),
            # ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    #ensure the transaction sender is the data_creator , i.e. the creator of the smart contract
                    Txn.sender() == Global.creator_address(),
                    #ensure there is less than 50 drt counter
                    App.globalGet(global_drt_counter) < Int(50),
                    #ensure there is atleast 2 arguments
                    Txn.application_args.length() == Int(7), # instruction, name, amount, url of binary, hash of binary, note, exchange price
                    #ensure the creator has contributed, i.e. there is data to create a drt from
                    creator_times_contributed >= Int(1),
                )
            ),
            #create drt and record asset id
            #name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr
            asset_id.store(inner_asset_create_txn(Txn.application_args[1],DRT_UNIT_NAME ,Txn.application_args[2], Txn.application_args[3] ,Txn.application_args[4], Txn.application_args[5])),
            #store DRT price in contract alongside asset id in globals
            exchange_rate.store(Btoi(Txn.application_args[6])),
            App.globalPut(itoa(asset_id.load()),exchange_rate.load()),
            #incremement counter
            App.globalPut(global_drt_counter, App.globalGet(global_drt_counter) + Int(1)),
            Approve(),
        )
```
### 3.2.3 Create Contributor Token and Append DRT Method
This method is triggers the `init_create_contributor_append` subroutine when smart contract creator adds the "contributor_append_token" instruction to the first argument of the application call. 
The purpose of the contributor token is to keep track of who has contributed to the data pool for when a data contributor wants to claim fees. The purpose of the append DRT is to understand who would like to become a contributor when they redeem the Append DRT.  
The function performs a serious of checks to ensure the correct creation of the contributor token. 
* default transaction checks
* ensures that the only the smart contract creator can call this function
* the contributor token does not already exist and can only be created once
* the append DRT does not already exist and can only be created once
* check that the creator has opted into the assets
* that the supplied hash is not empty
* check the contributor has not contributed data before.

Following this, the function makes use of the `inner_asset_create_txn` to create the contributor token (ASA) and the Append DRT (ASA), providing it with 6 arguments (DRT name, DRT unit name, supply, url of DRT, and note ). The asset ID of the contributor token is captured from this function and stored in the global variable of the smart contract `global_contributor_asset_id`. The asset ID of the Append DRT is captured from this function and stored in the global variable of the smart contract `global_contributor_asset_id`. This is done to keep a record of the ID of the created token to be able to check if a data contributor owns one of these tokens in their wallet.   
```python
@Subroutine(TealType.none)
    def init_create_contributor_append():
        contrib_id = ScratchVar()
        append_id = ScratchVar()
        contrib_exist = App.globalGet(global_contributor_asset_id)
        append_exist = App.globalGet(global_append_asset_id)
        btoi_rate = Btoi(Txn.application_args[6])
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
                    Txn.sender() == Global.creator_address(), #ensure transaction sender is the smart contract creator
                    contrib_exist == Int(0), #ensure there is not already a data contributor token created
                    append_exist == Int(0),  #ensure there is not already append DRT created
                )
            ),
            #name: Expr, unit_name: Expr, amount: Expr, asset_url: Expr, binHash: Expr, note: Expr
            contrib_id.store(inner_asset_create_txn(Txn.application_args[1],Txn.application_args[2] ,Txn.application_args[3], DEFAULT_URL , DEFAULT_HASH, DEFAULT_NOTE)), #use scratch variable to store asset id of contributor token
            append_id.store(inner_asset_create_txn(Txn.application_args[4],Txn.application_args[5], Txn.application_args[3], DEFAULT_URL , DEFAULT_HASH, DEFAULT_NOTE)), #use scratch variable to store asset id of contributor token

            
            #store asset id in gloabl variable
            App.globalPut(global_contributor_asset_id,contrib_id.load()), 
            App.globalPut(global_append_asset_id,append_id.load()), 
            
            #store new price
            App.globalPut(itoa(append_id.load()),btoi_rate),
            Approve(),
        )
```
### 3.2.4 Add data creators contribution on initialisation
This method is triggers the `init_add_creator_contribution` subroutine when smart contract creator adds the "add_creator_as_contributor" instruction to the first argument of the application call. 
This instruction is only triggered during the creation of the data pool and can only be triggered once. The purpose is for the data creator to initialise the creators first contribution to the data pool and the data creator is sent the first contributor token.
The function performs a series of checks before initialising the first data package. 
* default transaction checks
* ensures that the only the smart contract creator can call this function
* ensures the creator has not already initialised the data pool
* ensures the creator has opted into the contributor token 
* check the creator has opted into the application 
* ensures the data package has is not zero

Following this, the function makes use of the `inner_asset_transfer_txn` to transfer the contributor token (ASA) to the creators account. The local variables of the contributors account are updated.   
```python
@Subroutine(TealType.none)
    def init_add_creator_contribution(added_account: Expr, asset_id: Expr):
        accountAssetBalance = AssetHolding.balance(added_account, asset_id) #check creator has opted into contributor
        new_rows = Btoi(Txn.application_args[1]) #store rows of data to append
        royalty_fee = compute_royalty_fee(added_account) #compute creator royalty fee
        new_hash = Txn.application_args[2] #store the new data hash
        creator_no_contributed = App.localGet(Txn.sender(),local_no_times_contributed)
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
                    #check the sender of the transactrion is the smart contract creator
                    Txn.sender() == Global.creator_address(),
                    #check that the recevier of the token has opted in. 
                    accountAssetBalance.hasValue(),
                    #check the passed asset is the equal to the globally stored one
                    App.globalGet(global_contributor_asset_id) == Txn.assets[0],
                     #ensure there is atleast 3 arguments
                    Txn.application_args.length() == Int(3), #ensure there is add contributor arguments
                    #check added_account is opted in 
                    App.optedIn(added_account, Global.current_application_id()),
                    #ensure royalty fee is zero for added account
                    royalty_fee == Int(0),
                    # ensure hashes are not the same
                    new_hash != App.globalGet(global_data_package_hash),
                    #ensure new hash not nothing
                    new_hash != Bytes(""),
                    #ensure added account is creators address
                    added_account == Global.creator_address(),
                    #ensure creator has not already contributed
                    creator_no_contributed == Int(0),
                )
            ),
            #send contributor asset to creator
            inner_asset_transfer_txn(asset_id, Int(1), Txn.sender()),
        
            # add contribution counter in local variable
            App.localPut(added_account, local_no_times_contributed, Int(1)),           
            # add new row average to local
            App.localPut(Txn.sender(),local_g_drt_payment_row_average, App.globalGet(global_drt_payment_row_average)),    
            # add no of rows contributed
            App.localPut(added_account,local_rows_contributed, (Btoi(Txn.application_args[1]) + App.localGet(added_account, local_rows_contributed))),
        
            #update global hash 
            App.globalPut(global_data_package_hash, new_hash),
            #update global row counter
            App.globalPut(global_dataset_total_rows, (new_rows + App.globalGet(global_dataset_total_rows))),

            Approve(),
        )
```

### 3.2.5 Add additional data from the creator Method
This method is triggers the `add_creator_contribution` subroutine when smart contract creator wants to add more additional data after initialisation. To do the enclaves account has to sign a transaction to validate and verify the incoming data with the instruction  "creator_data_validation_add" added to the first argument of the application call.
The application call also includes the additional rows of data to add to the creators count and the new data package hash as well as an approval boolean.
The function performs a series of checks before the additional data is added recorded on the smart contract. 
* default transaction checks
* ensures that the only the enclave account can call this function
* ensures the account adding the data is the creator of the smart contract account
* checks the validation of the data is approved
* checks the creator of the smart contract has opted into the contributor token and currently holds a balance of 1
* checks the creator has already contributed during initialisation of the pool
* checks the creator is still opted in to the smart contract
* ensures the new hash does not equal the old one and that it is not empty
* ensures there is no pending royalty fee for the creator to claim

Upon successfully approving the above checks, the following happens:
1. the current global `global_drt_payment_row_average` variable is stored in the local account variable of the creator
2. the length of rows contributed to the data pool is stored in the local account of the creator. If the creator has already added data and there is no royalty fee to claim ,i.e. a DRT has not been purchased since they were first added, then the new length of rows of data is added to the existing length. 
3. the counter to keep track of the no. of times the creator has contributed is updated in their local account variables
4. the total length of the data pool rows is updated to include the new length of data rows added. 
5. the new hash of the data package is updated.
 
```python
     @Subroutine(TealType.none)
    def add_creator_contribution():
        
        accountAssetBalance = AssetHolding.balance(Txn.accounts[1], Txn.assets[0]) #check creator has opted into contributor and has a contributor token
        royalty_fee = compute_royalty_fee(Txn.accounts[1]) #compute creator royalty fee
        creator_no_contributed = App.localGet(Txn.accounts[1],local_no_times_contributed) #store no times contributed
        
        
        new_rows = Btoi(Txn.application_args[1]) #store rows of data to append, gathered from enclave
        new_hash = Txn.application_args[2] #store the new data hash, gathered from enclave
        approved = Btoi(Txn.application_args[3]) #approved yes (1) or no (0)
        
        return Seq(
            accountAssetBalance,
            #basic santiy checks
            defaultTransactionChecks(Int(0)),
            program.check_self(
                 group_size=Int(1), #ensure 2 transactions
                 group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    #check the sender of transaction 1 is the enclave address
                    Txn.sender() == App.globalGet(global_enclave_address),
                    #check the sender of transaction 2 is the enclave
                    Txn.accounts[1] == Global.creator_address(),
                    # #check it is approved
                    approved == Int(1),
                    # #check that the receiver of the token has opted in. 
                    accountAssetBalance.hasValue(),
                    #ensure asset provided is the same as contributor asset ID
                    Txn.assets[0] == App.globalGet(global_contributor_asset_id),
                    # #ensure there is atleast 4 arguments
                    Txn.application_args.length() == Int(4),
                    #check creator is still opted in 
                    App.optedIn(Txn.accounts[1], Global.current_application_id()),
                    #ensure royalty fee is zero for creator
                    royalty_fee == Int(0),
                    #ensure hashes are not the same
                    new_hash != App.globalGet(global_data_package_hash),
                    #ensure new hash not nothing
                    new_hash != Bytes(""),
                    #ensure creator has already contributed during initialisation
                    creator_no_contributed >= Int(1),
                )
            ),
            # add contribution counter in local variable
            App.localPut(Txn.accounts[1], local_no_times_contributed, (creator_no_contributed+Int(1))),       
            # add new row average to local
            App.localPut(Txn.accounts[1],local_g_drt_payment_row_average, App.globalGet(global_drt_payment_row_average)),    
            # add no of rows contributed
            App.localPut(Txn.accounts[1],local_rows_contributed, (new_rows + App.localGet(Txn.accounts[1], local_rows_contributed))),
        
            #update global hash 
            App.globalPut(global_data_package_hash, new_hash),
            #update global row counter
            App.globalPut(global_dataset_total_rows, (new_rows + App.globalGet(global_dataset_total_rows))),
            Approve(),
        )

```
### 3.2.5 Update DRT Price Method
This method is triggers the `update_drt_price` subroutine when smart contract creator adds the "update_drt_price" instruction to the first argument of the application call.  
Note: 3000000 microAlgos == 3 Algos. 

The function performs a serious of checks to ensure a DRT exchange price is correctly updated:
* default transaction checks
* ensures that the only the smart contract creator can call this function
* the DRT exists by looking up the DRT asset ID in the global variables. 

Following this, the function updates the price of the specified DRT.


The DRT is stored in the global variables with the following format:
```json
{
 "<Asset_ID>":"3000000"
}
``` 

```python
@Subroutine(TealType.none)
    def update_drt_price():
        drt_exist = App.globalGetEx(Int(0), itoa(Txn.assets[0])) #Int(0) represnets the smart contract address
        btoi_rate = Btoi(Txn.application_args[1])
        return Seq(
            drt_exist,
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
                    #ensure that this drt exists
                    drt_exist.hasValue(),
                )
            ),
            #update data package to new hash
            App.globalPut(itoa(Txn.assets[0]),btoi_rate),

            Approve(),
        )
```
### 3.2.6 Buy DRT Method
This method is triggers the `buy_drt` subroutine when smart contract creator adds the "buy_drt" instruction to the first argument of the application call.  
This method requires the buyer of the DRT to have opted into the asset they want to purchase.
Calling this method makes use of [atomic transfers](https://developer.algorand.org/docs/get-details/atomic_transfers/#:~:text=On%20Algorand%2C%20atomic%20transfers%20are,are%20implemented%20on%20other%20blockchains.) in algorand through a single group transaction containing the following 2 transactions:
1. The first one is a NoOp application call with 3 arguments: the “buy_drt” argument, the amount of the DRT to buy, and the asset id of the DRT.
2. The second transaction is a payment (that pays the full price of the DRT). The receiver is the contract itself.

The function performs a serious of checks to ensure a DRT is correctly bought:
* default transaction checks for both transactions
* check there are two transactions in a single group transaction
* checks the second transaction is a payment transaction
* ensures that the DRT exists by looking up the DRT asset ID in the global variables
* checks the correct amount is paid by multiplying the exchange rate by the amount of DRTs bought
* checks the payment transaction receiver is the smart contract
* check the user has opted into the DRT they want to purchase
* check there is enough supply of the DRT being purchased
* check that the sender of the first transaction is the same sender of the second transaction

Following this, the function computes the new global `global_drt_payment_row_average` and stores it. It also updates the current value of fees stored in the global variable `global_total_fees`. 
Finally, the `inner_asset_transfer_txn` function is triggered to transfer the purchased DRT(s) to the transaction sender.

```python
@Subroutine(TealType.none)
    def buy_drt():
        assetToBuy = Gtxn[0].assets[0]
        paymentAmount = Gtxn[1].amount()
        assetExchangeRate = App.globalGet(itoa(assetToBuy))
        drt_exist = App.globalGetEx(Int(0), itoa(assetToBuy))
        buyerOptIn = AssetHolding.balance(Gtxn[0].sender(), assetToBuy)
        assetSupply = AssetHolding.balance(Global.current_application_address(), assetToBuy)
        g_n = compute_global_drt_payment_row_average(App.globalGet(global_drt_payment_row_average), App.globalGet(global_dataset_total_rows) , paymentAmount)
        return Seq(
            defaultTransactionChecks(Int(0)),  # Perform default transaction checks
            defaultTransactionChecks(Int(1)), # Perform default transaction checks
            drt_exist,
            buyerOptIn,
            assetSupply,
            #basic sanity checks
            program.check_self(
                group_size=Int(2), #ensure 2 transaction
                group_index=Int(0),
            ),
            program.check_rekey_zero(1),
            Assert(
                And(
                    Gtxn[1].type_enum() == TxnType.Payment,
                    drt_exist.hasValue(), # Check drt exists
                    paymentAmount == (assetExchangeRate*Btoi(Gtxn[0].application_args[1])), # Check amount to be paid is correct (exchange rate * how many)
                    Global.current_application_address() == Gtxn[1].receiver(), # check the reciever of the payment (2nd transaction) is the app
                    buyerOptIn.hasValue(), #ensure the user has opted in to asset
                    assetSupply.value() >= Btoi(Gtxn[0].application_args[1]), #ensure there is enough supply
                    Gtxn[0].application_args.length() == Int(2),   #ensure there is atleast 2 arguments
                    Gtxn[0].sender() == Gtxn[1].sender(),
                    #g_n > Int(0), #g_n greater than 0
                )
            ),
            #store it 
            App.globalPut(global_drt_payment_row_average, g_n),
            App.globalPut(global_total_fees, (paymentAmount + App.globalGet(global_total_fees))),
             # if the above checks out, transfer asset
            inner_asset_transfer_txn(assetToBuy, Btoi(Gtxn[0].application_args[1]), Gtxn[0].sender()),
            
            Approve(),
        )

```
### 3.2.7 Claim Fees Method
This method is triggers the `claim_royalty` subroutine when a smart contract creator adds the "claim_fees" instruction to the first argument of the application call.  
This method requires that a user has been successfully added as a data contributor. The contributor asset ID is added in the foreign-assets array of the application call arguments.

The function performs a serious of checks to ensure the correct royalty fees are paid to the correct data contributor.
* default transaction checks for both transactions
* ensures that the provided asset ID is the same asset ID stored in the global `global_contributor_asset_id` variable
* check the application caller owns a data contributor token
* check the application caller has opted into the application
* checks the correct length of the application call arguments
* computes the royalty fee and checks that it is greater than zero
* checks the computed royalty fee is less than the current total fees recorded in the global `global_total_fees` variable

Following this, the function triggers the `inner_sendpayment` function to send payment from the smart contract to the royalty fee receiver. The local account variable `local_g_drt_payment_row_average` of the royalty receiver is reset to the current value of the global `global_drt_payment_row_average` and the global `global_total_fees` is updated by subtracting the royalty fee payment amount. 

```python
@Subroutine(TealType.none)
    def claim_royalty(account: Expr, asset_id: Expr):
        accountAssetBalance = AssetHolding.balance(account, asset_id)
        royalty_fee = compute_royalty_fee(account)
        fees_change = ScratchVar()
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
                    #check the passed asset is the equal to the globally stored one
                    App.globalGet(global_contributor_asset_id) == asset_id,
                    #check that the recevier of the token has opted in and has a balance of 1 contributor token
                    accountAssetBalance.hasValue(),
                    #ensure the correct amount of arguments
                    Txn.application_args.length() == Int(1), 
                    #check added_account has opted into smart contract
                    App.optedIn(account, Global.current_application_id()),
                    #ensure royalty fee is greater than zero account
                    royalty_fee > Int(0),
                    App.globalGet(global_total_fees) >= royalty_fee,
                )
            ),
            fees_change.store(royalty_fee),
            #transfer the amount
            inner_sendPayment(Txn.sender(), royalty_fee),
            #reset the local variable ( as if the user has rejoined the pool )
            App.localPut(account,local_g_drt_payment_row_average, App.globalGet(global_drt_payment_row_average)),          
            #minus fee payout from total fees collected
            App.globalPut(global_total_fees, (App.globalGet(global_total_fees) - fees_change.load())),
            #Approve
            Approve(),
        )
```
### 3.2.8 Redeeem Append DRT Method
This method triggers the `redeem_append_drt` subroutine when the argument "add_data_contributor" is added to the second transaction in a group transaction sent from the enclaves account. 
The purpose of this method is instruct the smart contract to add a data contributor. To be added as a data contributor, a user must purchase the Append DRT and redeem it. To redeem the Append DRT means to transfer the Append DRT asset back to the smart contracts account. 
Before a user can begin to redeem the Append DRT and be added as a data contributor the user is required to opt into the contributors token of the smart contract they would like to contribute to and the smart contract itself in addition to currently owning an Append DRT purchased from the same smart contract.

For this function to successfully add a data contributor, a group transaction is created. The group transaction consists of:
1. Txn 1: an asset transfer transaction of the Append DRT asset from the contributors account to the smart contracts account
2. Txn: an application call to the smart contract from the enclaves account instructing that the additional data has been validated and verified inside the enclave and the smart contract can add the sender (redeemer) of the append DRT asset as a data contributor.

The function performs a serious of checks to ensure a data contributor is correctly added:
* default transaction checks for both transactions
* checks the first transaction is a transfer transaction and that the asset transferred is the append DRT asset for this smart contract
* checks the sender of the first transaction has opted in to the smart contract and the contributor token
* checks the sender of the second transaction is the enclaves account
* checks the new hash of the data is not equal to the previous hash and is not zero
* checks the sender of the first transaction is the same account that is referenced in the second transaction from the enclave. 
* checks the sender of the first transaction has no pending royalty fees to claim

Upon successfully approving the above checks, the following happens:
1. the current global `global_drt_payment_row_average` variable is stored in the local account variable of the contributor
2. the length of rows contributed to the data pool is stored in the local account of the contributor. If the contributor has already added data and there is no royalty fee to claim ,i.e. a DRT has not been purchased since they were first added, then the new length of rows of data is added to the existing length. 
3. the counter to keep track of the no. of times the contributor has contributed is updated in their local account variables
4. the total length of the data pool rows is updated to include the new length of data rows added. 
5. the new hash of the data package is updated.
6. if the contributor already possess the contributor token then the contributor token is not sent to the contributor otherwise the contributor receives the contributors token.  

```python
@Subroutine(TealType.none)
    def redeem_append_drt():
        #added account
        contributor_account = Txn.accounts[1],
        #store senders asset holdings of contributor token to check for opting in 
        contributorOptIn = AssetHolding.balance(Txn.accounts[1], Txn.assets[0])
        #store asset id of append drt
        appendID = Gtxn[0].xfer_asset()
        #store rows of data to append
        new_rows = Btoi(Txn.application_args[1])
        #store the new data hash
        new_hash = Txn.application_args[2]
        # store approval
        approved = Btoi(Txn.application_args[3])
        #compute royalty fee for sender
        royalty_fee = compute_royalty_fee(Txn.accounts[1]) 
        
        return Seq(
             #basic sanity checks
            defaultTransactionChecks(Int(0)),  # Perform default transaction checks
            defaultTransactionChecks(Int(1)), # Perform default transaction checks
            program.check_rekey_zero(1),
           
            contributorOptIn,
            Assert(
                And(
                    #check group size
                    Global.group_size() == Int(2),
                    #check the attached account is equal to the account who sent the append drt
                    Txn.accounts[1] == Gtxn[0].sender(),
                    #check the attached asset is equal to the contributor token
                    Txn.assets[0] == App.globalGet(global_contributor_asset_id),
                    #check the sender of this transaction is the enclaves accounts
                    Txn.sender() == App.globalGet(global_enclave_address),
                    #check the first transaction was an asset transfer
                    Gtxn[0].type_enum() == TxnType.AssetTransfer,
                    #check the receiver of the asset transfer was the smart contract
                    Global.current_application_address() == Gtxn[0].asset_receiver(), # check the reciever of the asset transfer is the smart cotnract
                    #check the asset is the append drt
                    appendID == App.globalGet(global_append_asset_id),
                    #check sender of append drt has opted in to contributor token
                    contributorOptIn.hasValue(),
                    #check sender has opted into smart contract
                    App.optedIn(Txn.accounts[1], Global.current_application_id()),
                    #ensure royalty fee is zero for the redeeming account
                    royalty_fee == Int(0),
                    #ensure hashes are not the same
                    new_hash != App.globalGet(global_data_package_hash),
                    #ensure new hash not nothing
                    new_hash != Bytes(""),
                    #ensure approved
                    approved == Int(1),
                    #ensure asset amount is equal to 1
                    Gtxn[0].asset_amount() == Int(1),
                )
            ),
            # add contribution counter in local variable
            App.localPut(Txn.accounts[1], local_no_times_contributed, (App.localGet(Txn.accounts[1], local_no_times_contributed)+Int(1))),       
            # add new row average to local
            App.localPut(Txn.accounts[1],local_g_drt_payment_row_average, App.globalGet(global_drt_payment_row_average)),    
            # add no of rows contributed
            App.localPut(Txn.accounts[1],local_rows_contributed, (new_rows + App.localGet(Txn.accounts[1], local_rows_contributed))),
        
            #update global hash 
            App.globalPut(global_data_package_hash, new_hash),
            #update global row counter
            App.globalPut(global_dataset_total_rows, (new_rows + App.globalGet(global_dataset_total_rows))),

            Approve(),
        )
```