# Background
**NOTE:** For the mvp, all users interacting with the vault frontend will be required to sign up and generate a nautilus wallet. 

This document provides technical documentation on the smart contract used for the NTC MVP. 
The smart contract acts as a governing body to a data pool. This document will run through the PyTeal code of the smart contract and describe the methods to interact with it. 
The code will be split into two steps, the creation of the smart contract and an explanation of each subroutine within the code. 
It is assumed we will make use of the algorand Javascript SDK to automate the creation of a smart contract on the NTC frontend signed by the data pool creators nautilus wallet. The explanation of how the smart contract is deployed done is out of the scope of this document. 

Note on terminology:
* Dataset: this is the actual data that is uploaded and stored, e.g. a json, csv, excel, binary, or other file format
* Data pool: this represents a dataset and the characteristics of the dataset (e.g. the schema) the operations allowed on the data (e.g. DRTs), the smart contract managing these operations, and any metadata stored about the data.
* Data package: A dataset along with its schema definition and public and private metadata
* Combined data pool: A type of data pool that comprises a group of data pools, each with datasets originating from a different user
* Data entity: A constituent data pool that is part of a combined data pool

# Smart Contract Creation (approval program)
The smart contract consists of an approval program and a clearance program. The latter simply approves all requests, therefore let’s just focus on the former. 
We assume that the user who uploaded a dataset and created a data pool is the user who signed and deployed the smart contract. 

Lets start by defining the constants used in the smart contract app development.
```python
def approval():
    # Stored global variables
    global_data_package_hash = Bytes("data_package_hash")               # The hash of the data pool
    global_company_wallet_address = Bytes("company_wallet_address")     # The account of the nautilus wallet   
    global_contributor_asset_id = Bytes("global_contributor_asset_id")  # Asset ID of contributor token
    global_drt_counter= Bytes("drt_counter")                            # Counter of available DRTs
    global_drt_payment_row_average = Bytes("drt_payment_row_average")   # Computational variable for royalty fees
    global_dataset_total_rows = Bytes("dataset_total_rows")             # Computational variable for royalty fees
    global_total_fees = Bytes("total_fees")                             # Current total fees available
    
    # Stored local variables
    local_rows_contributed = Bytes("rows_contributed")                  # Computational variable for royalty fees 
    local_g_drt_payment_row_average = Bytes("g_drt_payment_row_average")# Computational variable for royalty fees
    local_no_times_contributed = Bytes("no_times_contributed")          # No. times contributed to pool
 
    # Methods
    op_create_drt = Bytes("create_drt")                                 # Method call
    op_update_data_package = Bytes("update_data_package")               # Method call
    op_contributor_token = Bytes("contributor_token")                   # Method call
    op_new_contributor = Bytes("add_contributor")                       # Method call   
    op_update_drt_price = Bytes("update_drt_price")                     # Method call
    op_buy_drt = Bytes("buy_drt")                                       # Method call
    op_claim_fees = Bytes("claim_fees")                                 # Method call
```


