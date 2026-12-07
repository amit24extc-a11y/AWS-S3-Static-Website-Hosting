# Task 8: Amazon DynamoDB Table Setup

## Objective
Create and configure a NoSQL database table using Amazon DynamoDB.

## 1. Table Creation
* Table Name: Task8Table
* Partition Key: ItemID
* Key Type: String
* Table Status: Active

## 2. Table Configuration
* Capacity Mode: Provisioned
* Read Capacity Units: 1
* Write Capacity Units: 1
* Secondary Indexes: None

## 3. Sample Data
Added sample data to the DynamoDB table.

| ItemID | Category | Description | Name |
|---|---|---|---|
| 101 | Electronics | Dell Laptop | Laptop |

## 4. Scan Operation
Successfully performed a Scan operation.
* Items Scanned: 1
* Items Returned: 1
* Efficiency: 100%

## 5. Additional Settings
* Encryption: AWS-owned key
* TTL: Off
* Point-in-Time Recovery: Off

## Result
Successfully created the DynamoDB table, inserted sample data, and verified the data using the Scan operation.
