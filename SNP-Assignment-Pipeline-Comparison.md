## Overview
This document is to capture the gene assignment comparison between the existing OT SNP Assignment pipeline (**S2G**) vs POSTGAP.

 
## The Comparison

* Latest POSTGAP [output](https://storage.cloud.google.com/otar024-postgap/postgap.20170322.txt.gz)
* Latest S2G output GRCH37 using GWAS [latest data](https://storage.googleapis.com/otar009-gwas/17.04/gwas_snp_2017_03_20.txt) 

|  Entity | POSTGAP | S2G |      
|:---|---:|---:|
| rs_id    | 63,889 | 28,541 |   
| ENSG*    | 18,275 |  8,951 |
| GeneName | 18,117 |  8,899 |

* note1: numbers are unique entity counts
* note2: POSTGAP only gwas_snps_ids with id_snp_is_gwas=TRUE 

![](https://cloud.githubusercontent.com/assets/6169985/24500363/f678df80-153c-11e7-9d2c-98fbdf954d7d.png)

We then ask:
* How many common snps (rs_id) has gene assignment between the 2 methods ? **19,503**
* Subsequently, for those common snps how many have the same ENSG* assignments ? **19,217**
* Then, for those common snps how many **DO NOT** have the same ENSG* assignments ? **9,277**
* What are a few examples of those with different ENSG* assignments ?
* How many snps is specific only to POSTGAP ? **44,386** 
* How many snps is specific only to S2G ? **9,037**

But note that _**19,217+9,277 NOT = 19,503**_.
As the same rs_id can have > 1 gene assignments in POSTGAP i.e
```sh
rs7741183 ENSG00000181472 ENSG00000131018 rsId_same
rs7741183 ENSG00000131018 ENSG00000131018 both_same
```

Let's look at rs_id with only 1 gene assignments from POSTGAP method and is different from S2G method. There are **76** rs_id that fit this criteria

|  rs_id | POSTGAP | S2G |      
|:---|---:|---:|
|rs117375698 | ENSG00000126524 (SBDS - reverse) | ENSG00000198874 (TYW1 - forward)|
|rs12996281  | ENSG00000153823 (PID1) | ENSG00000153820 (SPHKAP)|
