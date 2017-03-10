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
As the same rs_id can have > 1 gene assignments i.e
```sh
rs12484776      ENSG00000100354 ENSG00000100354 both_same
rs12484776      ENSG00000239900 ENSG00000100354 rsId_same
```