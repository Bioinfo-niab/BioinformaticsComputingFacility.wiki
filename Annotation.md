## 1. Blast similarity search

### Make blast database for similarity search
```
makeblastdb -in name_of_fasta_seq -input_type fasta -dbtype nucl -out name_of_output -parse_seqids
makeblastdb -in uniprot_sprot.fasta -input_type fasta -dbtype prot -out swisport -parse_seqids
```

### blast similarity search
```
nice -n 1 blastn -query longest_orfs.fn -db /Database/Nr  -max_target_seqs 1 -outfmt 6 -evalue 1e-05 -num_threads 2 > blastn.outfmt6
```

### For descriptive blast
```
nice -n 1 blastp -query longest_orfs.pep -db /Database/Nr -evalue 1e-05 -num_threads 2 -num_descriptions 10 -num_alignments 10 -out longest_orfs.blastp
```


## 2. InterPro
InterPro is a database which integrates together predictive information about proteins' function from a number of partner resources, giving an overview of the families that a protein belongs to and the domains and sites it contains

### InterProScan input file: FASTA file format
 '>seq1 Description of seq1.<br>
 MPIGSKERPTFFEIFKTRCNKADLGPISLNWFEELSSEAPPYNSEPAEESEHKNNNYEPN

```
# How to run interpro at NIAB server
./Bioinfo/interproscan-5.39-77.0/interproscan.sh -i test_all_appl.fasta

```
### Output format
In this version of InterProScan, you can retrieve output in any of the following five formats:<br>
    TSV: A simple tab-delimited file format<br>
    XML: The "IMPACT" XML format (XSD available here).<br>
    JSON: Full output of results in JSON format<br>
    GFF3: The GFF 3.0 format<br>
    HTML: An HTML representation of the protein matches<br>
    SVG: An Scalable Vector Graphics representation of the protein matches<br>

### Tab-separated values format (TSV) <br>
The TSV format presents the match data in columns as follows:<br>
    Protein Accession (e.g. P51587)<br>
    Sequence MD5 digest (e.g. 14086411a2cdf1c4cba63020e1622579)<br>
    Sequence Length (e.g. 3418)<br>
    Analysis (e.g. Pfam / PRINTS / Gene3D)<br>
    Signature Accession (e.g. PF09103 / G3DSA:2.40.50.140)<br>
    Signature Description (e.g. BRCA2 repeat profile)<br>
    Start location<br>
    Stop location<br>
    Score - is the e-value (or score) of the match reported by member database method (e.g. 3.1E-52)<br>
    Status - is the status of the match (T: true)<br>
    Date - is the date of the run<br>
    (InterPro annotations - accession (e.g. IPR002093) - optional column; only displayed if -iprlookup option is switched on)<br>
    (InterPro annotations - description (e.g. BRCA2 repeat) - optional column; only displayed if -iprlookup option is switched on)<br>
    (GO annotations (e.g. GO:0005515) - optional column; only displayed if --goterms option is switched on)<br>
    (Pathways annotations (e.g. REACT_71) - optional column; only displayed if --pathways option is switched on)<br>
