### Introduction

Inventory managent schema of the BMS is based on the [ICIS Inventory Management System](http://cropforge.github.io/iciswiki/articles/t/d/m/TDM_Inventory_Management_System_5.4_f229.html). 
The ICIS Inventory Management System is designed to manage inventory information for any entities, including genetic resources and breeders’ seed stocks. Within BMS though the main usage is to track the germplasm seed stocks.

### ims_lot Table

| Columns - Long Name (Name) | Description | Type | Length (bytes) |
|----|----|----|----|
| LOT_ID (LOTID) | The unique ID for each inventory lot | Integer | 4 |
| USER_ID (USERID) | ID of the user defining the current Lot. Links to the USERS table | Integer | 4 |
| ENTITY_TYPE (ETYPE) | This is the name of the table which contains the primary identification of the entities. For Example GERMPLSM if the entities are seed stocks. | Text | 15 |
| ENTITY_ID (EID) | Entity identification number belonging to the Lot. Eg GID for seed inventory. This field links to the table identified in ETYPE. | Integer | 4 |
| LOCATION_ID (LOCID) | Location identification number links to the LOCATION table in the IMS database. | Integer | 4 |
| SCALE _ID (SCALEID) | The scale in which the quantities of the entity are measured, for example, grams, kilograms, number of cans, number of packets. Links to the SCALE table in DMS | Integer | 4 |
| LOT_STATUS (STATUS) | Lot Status (0=Active or 1=Closed) | Integer | 4 |
| SOURCE (SOURCEID) | LOT_ID of the source lot if this lot is derived from another, else zero | Integer | 4 |
| COMMENTS (COMMENTS) | Description of lot or other notes | Text | 255 |

Each Lot is defined by a unique combination of ETYPE, EID, LOCID and SCALEID. The LOTID-ETYPE,EID relationship is a many to one relationship since there any be many lots of the same entity stored in different places or units. Each lot has a particular scale, for example grams, kilograms, number of cans or number or packets, etc. The field LOCID determines where the lot is stored. In the case of germplasm, lots can be identified with different generations of a line having the same GID but different storage location, or they can have different GIDs but be in the same location. Locations may be as precise as positions on a shelf, or as general as a single institute or even country.

### ims_transaction Table

| Columns - Long Name (Name) | Description | Type | Length (bytes) |
|----|----|----|----|
| TRANSACTION_ID (TRNID) | Unique transaction identification number | Integer | 4 |
| USER_ID (USERID) | ID of the user processing the current transaction. Links to the USERS table | Integer | 4 |
| LOT_ID (LOTID) | Identifies lot for this transaction. Links to LOT table | Integer | 4 |
| TRANSACTION_DATE (TRNDATE) | Date of the current transaction (ICIS date format YYYMMDD) | Integer | 4 |
| TRANSACTION_STATUS (TRNSTAT) | Transaction status: 0=Anticipated (Deposit or Reserved), 1=Confirmed (Stored or Retrieved), 9=Cancelled Transaction | Integer | 2 |
| TRANSACTION_QUANTITY (TRNQTY) | Quantity involved in transaction: Positive (+) for deposits, negative (-) for withdrawals | Real | 8 |
| COMMENTS (COMMENTS) | Description of transaction or other notes | Text | 255 |
| COMMITMENT_DATE (CMTDATE) | Commitment date for anticipated transactions, Zero for indefinite | Integer | 4 |
| SOURCE_TYPE (SOURCETYPE) | The type of the transaction source (e.g. LIST or STUDY) | Text | 10 |
| SOURCE (SOURCEID) | The particular ID of the source. (e.g. LISTID or STUDYID) | Integer | 4 |
| SOURCE_REC_ID (RECORDID) | The particular record where the transaction is obtained (e.g. specific LRECID in the LIST or OUNITID in the STUDY) | Long | 4 |
| PREVIOUS_AMOUNT (PREVAMOUNT) | The previous amount if a transaction was corrected | Real | 8 |
| PERSON_ID (PERSONID) | The ID of the requestor/donor. Links to the PERSONS table. | Long | 4 |
| BULK_WITH | The list of stock ID that it can be bulked together (comma-separated values)  | Text|200|
| BULK_COMPL | Indicates if bulking is completed (e.g. Y or N) | Text|10 |
| INVENTORY_ID | An alpha numeric identifier, stock ID |Text |35 |

The Transaction Table records inventory movement for each particular LOTID. Any LOTID used in the Transaction table needs to be defined in the Lot Table first. Each lot transaction has a transaction date and a quantity which can be either positive or negative. A positive quantity indicates that inventory is being put into the storage location and a negative quantity indicates that inventory is being taken from storage The field TRNSTAT indicates whether the Transaction is anticipated or confirmed. The TRNSTAT value and the sign of TRNQTY define four transaction types:

| Transaction type | Transaction status | Quantity | When used |
|----|----|----|----|
| Store | 1 - committed | Positive (+) | Inventory is physically placed in the storage location defined by the LotID in the Lot Table. The quantity “deposited” is added to the total quantity shown as “Available” for users |
| Remove | 1 - committed | Negative (-) | Inventory is physically taken from the storage location defined for the LotID in the Lot Table |
| Deposit | 0 - anticipated | Positive (+) | Inventory is NOT physically placed in storage yet, but is shown as existing.|
| Reserve | 0 - anticipated | Negative (-) | Seed is NOT physically taken from storage location yet, but needs to be reserved for a particular use |

### ims_stock_transaction Table

| Column Name | Description | Type | Length (bytes) |
|----|----|----|----|
|id | Unique stock transaction identification number | Integer| 4|
|listdata_project_id | | Integer|4 |
|trnid | |Integer | 4|
|recordid| |Integer |4 |

### ims_labelinfo Table

| Column Name | Description | Type | Length (bytes) |
|----|----|----|----|
|id | |Integer |4 |
|labelinfo_id | | Integer|4 |
|group_prefix | |Text |50 |
| labelitemcount| |Integer |4 |

### ims_label_otherinfo Table

| Column Name | Description | Type | Length (bytes) |
|----|----|----|----|
|id| | Integer| 4|
|otherinfo_id | |Integer |4 |
| labelinfo_id| |Integer |4 |
| group_prefix| |Text |50 |
| tablename| | Text |50 |
| fieldname| | Text |50 |
|foreign_fieldname | |Text |50 |



