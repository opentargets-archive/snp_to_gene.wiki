**_This is deprecated, see https://github.com/opentargets/data_release/wiki/SNP2GENE-Pipeline for up-to-date information._**


## Pipeline Overview
This pipeline is used to assigned SNPs from both EVA(ClinVar) and GWAS Catalog to genes along with their SO consequence term. 

The pipeline uses data from two sources:
* Ensembl VEP REST API
* Ensembl Perl API

If VEP JSON is returned for a given SNP, it will be assigned gene from transcript that has the **_most_severe_consequence_**. For intergenic SNPs (~35% of GWAS Catalog), No VEP JSON is returned. For these the nearest gene at the five prime end is determined using the Ensembl Perl API. 

The pipeline only assign to genes where the biotype is **_protein_coding & miRNA_**.

## Pipeline Prerequisite
* Obtain list of snps (TSV file) from EVA(ClinVAR) & GWAS, columns are:
  1. chromosome
  2. start_position
  3. end_position
  4. reference_allele **_( default : '-' )_**
  5. alternate_allele _**( default : '-' )**_
  6. strand           _**( default : '-' )**_
  7. variation type   _**( INS/DEL/DUP, default : '-' )**_
  8. rs_id            _**( default : '-1' if rs_id not available )**_
  9. rcv_id           _**( EVA only)**_
  10. ncbi_gene_id    _**( EVA only)**_
  11. nsv_id          _**( EVA only)**_

```sh
7	4781213	4781216	GGAT	TGCTGTAAACTGTAACTGTAAA	+	INS	rs397704705	RCV000000012	9907	-1	indel
7	4787735	4787748	GGACCTGCCCTGCT	-	+	DEL	rs397704709	RCV000000013	9907	-1	deletion
11	126275389	126275389	C	T	+	INS	rs267606829	RCV000000015	55572	-1	single nucleotide variant
11	126277517	126277517	A	G	+	INS	rs267606830	RCV000000016	55572	-1	single nucleotide variant
6	26092913	26092913	G	A	+	INS	rs1800562	RCV000000019	3077	-1	single nucleotide variant
6	26092913	26092913	G	A	+	INS	rs1800562	RCV000000020	3077	-1	single nucleotide variant
6	26092913	26092913	G	A	+	INS	rs1800562	RCV000000021	3077	-1	single nucleotide variant
6	26092913	26092913	G	A	+	INS	rs1800562	RCV000000022	3077	-1	single nucleotide variant
6	26092913	26092913	G	A	+	INS	rs1800562	RCV000000023	3077	-1	single nucleotide variant
6	26092913	26092913	G	A	+	INS	rs1800562	RCV000000024	3077	-1	single nucleotide variant
```
## Post-Pipeline Action
* Handover the output to both EVA & GWAS for generation of JSON evidence string 

## Previous Release Statistics
### _GWAS_
|  Release | 17.02 | 17.04 | 17.06 | 17.09 | 17.12 | 18.02 | 
|---:|---:|---:|---:|---:|---:|---:|
| unique rs_id counts   | 28,421 | 29,817 | 41,627 | 48,293 | 56,740 | 59,187 |
| unique rs_id annotated| ? | 28,350 | 39,746 | 45,847 | 53,408 | 56,137 |
| % rs_id annotated     | ? | 95% | 95.5% | 94.93% | 94.12% | 94.84% |

### _EVA_
|  Release | 17.02 | 17.04 | 17.06/09/12 | 18.02 |        
|---:|---:|---:|---:|---:|
| unique rs_id counts   | 44,843 | 49,392 | 62,185 | 73,091 |
| unique rs_id annotated| ? | 44,434 | 58,146 | 65,378 |
| % rs_id annotated     | ? | 89.96% | 93.50% | 89.44% |
* excluding NT expansion

## Pipeline Setup
### Library/pipeline & Enviroment Setup
* Clone snp_to_gene pipeline
```sh
   cd ${HOME}/work/pipeline
   git clone https://github.com/opentargets/snp_to_gene.git
```
* Clone latest release of required Ensembl & Ensembl Variation API:
```sh
   cd ${HOME}/work/lib/
   git clone https://github.com/Ensembl/ensembl.git
   git clone https://github.com/Ensembl/ensembl-variation.git

```
* Execute enviroment setup script:
```sh
  cd /homes/ckong/work
  export ensembl_cvs_root_dir=`pwd`/lib
  export PERL5LIB=${ensembl_cvs_root_dir}/ensembl/modules:$PERL5LIB
  export PERL5LIB=${ensembl_cvs_root_dir}/ensembl-variation/modules:$PERL5LIB
  echo $PERL5LIB $PATH
```
### Running the Pipeline
* Split identifier file into smaller chunks of variants each
```sh
  cd [snp_list_file_directory]

  split -l [chunk_size] [snp_list_file].txt [prefix]
  split -l 5000 gwas_snp_2018_01_25.txt chunkGWAS_
  split -l 5000 clinvarOct17_coords_20180129.tsv chunkEVA_
```
* Create a chunk file list
```sh
  ls [prefix]* > chunk_file_list.txt
  ls chunkGWAS_* > chunk_file_list.txt
```
* Execute pipeline on lsf farm
```sh
   cd ${HOME}/work/pipeline/snp_to_gene
   
   while read line
   do
     echo process $line
     bsub -q [farm_queue] "perl snp_assignment.pl [snp_list_file_directory]/$line > [snp_list_file_directory]/$line.out "
   done < [snp_list_file_directory]/chunk_file_list.txt

   while read line
   do
       echo process $line
       bsub -q production-rh7 "perl snp_assignment.pl data/$line > data/$line.out "
   done < data/chunk_file_list.txt
```
### Pipeline Output 
* Output TSV-separated file, columns are:
  1. rs_id
  2. In Ensembl check (1 for yes, 0 for no)
  3. Ensembl gene stable ID
  4. Gene symbol
  5. SO term
  6. Distance to nearest gene at 5’ (0 for intragenic variants)
```sh
  rs397704705     1       ENSG00000242802 AP5Z1   stop_gained     0
  rs397704709     1       ENSG00000242802 AP5Z1   frameshift_variant      0
  rs267606829     1       ENSG00000110074 FOXRED1 stop_gained     0
  rs267606829     1       ENSG00000110074 FOXRED1 stop_gained     0
  rs267606830     1       ENSG00000110074 FOXRED1 missense_variant        0
```
### Post-processing of Output
* Merge output from chunk_file_list.txt
```sh
  cat *.out > [merge_of_all_chunk_files].out
  cat data/*.out > data/mergeGWAS.out
``` 
* Remove duplicate lines 
```sh
  sort [merge_of_all_chunk_files].out | uniq
  sort data/mergeGWAS.out | uniq > data/mergeGWAS_uniq.out 
```





