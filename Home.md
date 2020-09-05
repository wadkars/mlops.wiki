# Use Case 1 

A cloud provider has several millions of VM's running serving millions of customers. A VM reports CPU utilization every 30 seconds. A RDBMS maintains mapping between a VM-id and customer account number. 

Our metrics generation system support calculating an exponential moving averages (Mean) of CPU utilization per VM for a sliding window of time. Customers want the ability to provide custom values for window and slide duration. They also want to define the threshold percentage and number of consecutive readings. If the exponential moving average is more than the threshold for a the defined number of consecutive readings, an alert will be generated for the customer.

## Constraints

1. Window duration cannot be more than 2 hours.
2. Slide duration cannot be less than 1 minute and more than 15 mins.
3. Updates to the customer defined thresholds and durations should be effective within 1 minute

## Goals of this demo

1. Not all master data is small. Broadcast streams are great but Connected Streams are necessary in IoT style use-cases where we have millions of devices with as much master data
2. Reporting change to Master Data with low SLA needs to support reliable push based support for updates on a RDBMS
3. RDBMS is a reliable tool to store master data and needs to be supported in Big Data Streaming architecture
4. gRPC support polygot language based system which are necessary in MLOps world where Data-Engineering systems (developed in Java) interact with ML Systems (Developed in Python).
