## Overview
This document is to capture the gene assignment comparison between the existing OT SNP Assignment pipeline (**S2G**) vs POSTGAP.

 
## The Comparison

* Latest POSTGAP [output](https://storage.googleapis.com/otar024-postgap/postgap.20170307.txt.gz)
* Latest S2G output

|  Entity | POSTGAP | S2G |      
|:---|---:|---:|
| rs_id    | 40,557 | 27,500 |   
| ENSG*    | 17,034 |  9,489 |
| GeneName | 16,910 |  8,614 |
* note: numbers are unique entity counts

![](https://cloud.githubusercontent.com/assets/6169985/23795177/fc919ecc-058b-11e7-9b3c-e40e718d1122.png)

We then ask:
* How many common snps (rs_id) has gene assignment between the 2 methods ? **16,863**
* Subsequently, for those common snps how many have the same ENSG* assignments ? **15,784 (~94%)**
* Then, for those common snps how many **DO NOT** have the same ENSG* assignments ? **8,626**
* What are a few examples of those with different ENSG* assignments ?
* How many snps is specific only to POSTGAP ? **23,694** 
* How many snps is specific only to S2G ? **10,637**

But note that _**15,784+8,626 NOT = 16,863**_.
As the same rs_id can have > 1 gene assignments in POSTGAP i.e
```sh
rs12484776      ENSG00000100354 ENSG00000100354 both_same
rs12484776      ENSG00000239900 ENSG00000100354 rsId_same
rs118067775     ENSG00000079387 ENSG00000139620 rsId_same
rs118067775     ENSG00000139620 ENSG00000139620 both_same
rs118067775     ENSG00000174243 ENSG00000139620 rsId_same
rs118067775     ENSG00000005175 ENSG00000139620 rsId_same
rs118067775     ENSG00000255863 ENSG00000139620 rsId_same
rs118067775     ENSG00000152556 ENSG00000139620 rsId_same
rs118067775     ENSG00000169884 ENSG00000139620 rsId_same
```

Let's look at rs_id with only 1 gene assignments from POSTGAP method and is different from S2G method. There are 650 rs_id that fit this criteria
```sh
rs886716        ENSG00000122548 ENSG00000086300 rsId_same       
rs4460176       ENSG00000254106 ENSG00000112893 rsId_same       
rs7014900       ENSG00000253207 ENSG00000164796 rsId_same       
rs2608053       ENSG00000256655 ENSG00000280151 rsId_same       
rs1847505       ENSG00000197991 ENSG00000280165 rsId_same       
rs6009583       ENSG00000188511 ENSG00000100425 rsId_same       
rs17665162      ENSG00000180872 ENSG00000226733 rsId_same       
rs12306296      ENSG00000181234 ENSG00000255595 rsId_same       
rs10916248      ENSG00000269358 ENSG00000143756 rsId_same       
rs941823        ENSG00000269120 ENSG00000150907 rsId_same   
```