## 4. Requirement Specifications:

### 4.1 Hardware Requirement

We require a computer system which has minimum 8 GB RAM and 8 GB disk space to run the virtual machine. 

### 4.2 Software Requirement

We have used Oracle Virtualbox as the virtualization hypervisor on which we ran the Cloudera (python) virtual machine (cloudera-quickstart-vm-5.4.2-0-virtualbox). This gives as the necessary environment required to run the Hadoop ecosystem.

### 4.3 Language Used

The mapper and reducer files have been coded in Python language. Basic knowledge of the Hadoop ecosystem is required to implement this project.

### 4.4 Data Set Used 
The input file that we have chosen is that of a product inventory of a chain store located in many places in the United States.

## System Design

1. **MapReduce is a type of Divide and Conquer Programming model.**

MapReduce algorithm works on dividing the data into many blocks, and processing them individually and recombining them for getting the result. 

a) HBase uses BloomFilters for Reading. <br>
b) Hive uses Avro, RC or ORC type of storage formats. <br>

2. **The output of the mapper is stored as a SequenceFile format.** <br>
-- Quite similar to the Collections object in Java

### Implementation Details:

For this project we be aimed to complete the following objectives:-
	
1. Arrange a big data file. Since we won't be able to store a big data file on our conventional storage devices so we'll have it in a compressed form.
2. We'll then interpret the data using the software named *HADOOP*.  <br>
Basically there's six tasks involved in data mining: <br>
  a) Anomaly detection <br>
  b) Association of the detected data/rule learning <br>
  c) Clustering <br>
  d) Cluster classification <br>
  e) Regression <br>
  f) Summarization <br>
3. After we mined the data, the results were collected.
4. As soon as the results are validated the data was graphed.

## 6. Modules 

### 6.1 Initialization and Installation of Software

### 6.2 Development of Mapper and Reducer programs

### 6.3 Execution of Mapper and Reducer programs

### 6.4 Visualization of the output obtained from the analysis

## 7. Result