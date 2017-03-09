## Overview
This document is to capture the gene assignment comparison between the existing OT SNP Assignment pipeline (**S2G**) vs POSTGAP.

 
## The Comparison

* Latest POSTGAP [output](https://storage.googleapis.com/otar024-postgap/postgap.20170307.txt.gz)
* Latest S2G output

|  Entity | POSTGAP | S2G |      
|:---|---:|---:|
| rs_id    | 84,600 | 27,500 |   
| ENSG*    | 19,156 |  9,489 |
| GeneName | 18,966 |  8,614 |
* note: numbers are unique entity counts

>We then ask:
* How many common snps (rs_id) has gene assignment between the 2 methods ?
* Subsequently, for those common snps how many have the same ENSG* assignments ?
* Then, for those common snps how many **DO NOT** have the same ENSG* assignments ?
* What are a few examples of those with different ENSG* assignments ?
