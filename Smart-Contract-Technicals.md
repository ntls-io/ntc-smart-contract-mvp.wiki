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
`


`
