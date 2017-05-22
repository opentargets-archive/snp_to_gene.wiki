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
|  Release | 16.12 | 17.02 | 17.04 | 17.06 |
|---:|---:|---:|---:|---:|
| unique rs_id counts   | 28,449 | 29,817 | 42,974 | 41,332 |
| unique rs_id annotated| 27,500 | 28,833 | 42,537 | xxxx |
| % rs_id annotated | 96.66% | 96.66% | 98.98% | |

### _EVA_
|  Release | 16.12-EVA | 17.02-EVA | 17.04-EVA | 17.06-EVA |       
|---:|---:|---:|---:|---:|
| unique rs_id counts   | 42,974 | 44,843 | 49,392 (NO NT expansion) | 62,185 (NO NT expansion) |
| unique rs_id annotated| 42,537 | 44,568 | 47,083 (NO NT expansion) | 61,755 (NO NT expansion)

### Table: Unique ENSG genes assigned
|  Release | 16.12 | 17.02 | 17.04 | 17.06 |    
|:---|---:|---:|---:|---:|
| EVA   |  3555 |  ?   | 3724 | 4108 |   
| GWAS  |  8543 | 9489 | 9699 | |

#### Table: SO annotation profile 
|  Release | 16.12-GWAS | 17.02-GWAS | 16.12-EVA | 17.04-EVA |      
|:---|---:|---:|---:|---:|
| 5_prime_UTR_variant        |217 |223 |108   |96  |
| inframe_insertion          |0   |0   |183   |157 | 
| synonymous_variant         |397 |419 |257   |315 |
| 3_prime_UTR_variant        |714 |747 |34    |36  |
| stop_gained                |16  |18  |10208 |8465|
| splice_region_variant      |78  |98  |947   |807 |
| start_lost                 |0   |0   |321   |256 |
| splice_donor_variant       |2   |2   |2395  |2002|
| stop_lost                  |1   |1   |85    |69  |
| protein_altering_variant   |0   |0   |39    |46  |
| splice_acceptor_variant    |3   |3   |1763  |2063|
| downstream_gene_variant    |788 |819 |1     |1   |
| missense_variant           |925 |970 |30686 |22358|
| coding_sequence_variant    |1   |1   |19    |35  |
| upstream_gene_variant      |1079|1140|27    |23  |
| nearest_gene_five_prime_end|6866|12038|173  |32  |
| frameshift_variant         |4   |4    |12360|10632|
| intron_variant             |13372|14089|365 |278 |
| inframe_deletion           |0   |0    |871  |778 |
| transcript_ablation        |na  |na   |na   |51  |
| non_coding_transcript_exon_variant|na |na |na |1 |
| mature_miRNA_variant       |na  |na   |na |3 |

## Pipeline Setup
### Code checkout
* Clone snp_to_gene pipeline
```sh
   cd ${HOME}/work/pipeline
   git clone https://github.com/opentargets/snp_to_gene.git
```
* Clone latest release of required Ensembl Modules:
```sh
   cd ${HOME}/work/pipeline/
   export ensembl_cvs_root_dir=`pwd`/lib
   ./snp_to_gene/checkout_ensembl.sh ${ensembl_cvs_root_dir} release/86
```
* Create setup script:
```sh
  ./snp_to_gene/create_setup_script.sh ${ensembl_cvs_root_dir}
```
### Enviroment setup
* Setup root directory
```sh
   cd ${HOME}/work
   export ensembl_cvs_root_dir=`pwd`/lib
```
* Setup PERL5LIB & PATH
```sh
   . ${ensembl_cvs_root_dir}/setup.sh
   echo   $PERL5LIB $PATH
```

### Running the Pipeline
* Split identifier file into smaller chunks of 2000 variants each
```sh
  split -l 2000 [input_file].txt [prefix_for_chunk_file]

  # example :
  split -l 2000 snp_2017_01_26.txt chunk_
```
* Create a chunk file list
```sh
  ls [prefix_for_chunk_file]* > chunk_file_list.txt
 
  # example : 
  ls chunk_* > chunk_file_list.txt
```
* Execute pipeline on lsf farm
```sh
   cd ${HOME}/work/pipeline/snp_to_gene
   
   while read line
   do
	echo process $line
	echo bsub -q [farm_queue] "perl snp_assignment.pl $line > $line.out "
	     bsub -q [farm_queue] "perl snp_assignment.pl $line > $line.out "
   done < chunk_file_list.txt

   # example :
   while read line
   do
       echo process $line
       bsub -q production-rh7 "perl snp_assignment.pl snp_list/eva/$line > snp_list/eva/$line.out "
   done < snp_list/eva/chunk_file_list.txt 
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
``` 
* Remove duplicate lines 
```sh
  sort [merge_of_all_chunk_files].out | uniq
```





