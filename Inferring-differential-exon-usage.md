### 1. Prepare genome gff file for exon counting

python dexseq_prepare_annotation.py ../../Genome/BIndicus_Brahman_GCA_003369695.2/Bos_indicus_hybrid.UOA_Brahman_1.99.gtf BosIndicus_DEXSeq_Chr.gff


### 2. Read counting for Exon by converting BAM into SAM

nohup find ../StarAlignment/ -name "*Aligned.out.bam"|while read file; do Sample=$(basename ${file%Aligned.out.bam}); echo $file $Sample; samtools view $file -O SAM -o $Sample".sam" -@ 20; python dexseq_count.py BosIndicus_003369695.DEXSeq.chr.gff $Sample".sam" $base"_DEXSeqCount.txt"; rm $Sample".sam"; done &


### 3. Bos indicus: gene id and decription extraction from gff file

 less Genome/Btaurus/Bos_taurus.ARS-UCD1.2.99.gff3|grep "ID=gene:"|grep "description"|cut -f 1,4,5,7,9|sed 's/\[.*$//'|sed 's/ID=gene://;s/;biotype=protein_coding;/;/'|sed 's/Name=//;s/description=/;/'|sed 's/;;/;/g'|sed 's/;/\t/' >Bostaurus_gffId_description.txt

