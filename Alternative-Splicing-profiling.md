### ASprofile: is a suite of programs for extracting, quantifying and comparing alternative splicing (AS) events from RNA-seq data.

ASprofile  --   extract and compare AS events from RNA-seq data from multiple tissues or conditions

DESCRIPTION

 ASprofile consists of several programs for extracting (extract-as), quantifying (extract-as-fpkm) and comparing (collect-fpkm) AS events from transcripts assembled from RNA-seq data in multiple conditions, e.g. tissues.

### Input:  a GTF transcript file, such as that created by Cufflinks, and compares all pairs of transcripts within a gene to determine exon-intron structure differences that indicate an AS event. To determine AS events among multiple samples, the input file should be the concatenation of the transcript files of individual samples, with the gene names reconciled across the samples to allow comparison. The same event may be discovered and reported multiple times, from different transcripts. For this reason, we recommend that you run the script summarize_as to create a non-redundant listing (catalog) of all events. This format is also required for the rest of the programs in the ASprofile suite.

Currently implemented splicing event: exon skipping (SKIP), cassette exons (MSKIP), alternative transcript start and termination (TSS, TTS), retention of single or multiple introns (IR, MIR), and alternative exon (AE). 

In addition, variations on these classes that allow for some 'wiggle' room at the boundaries of the surrounding features are also reported, prefixed with 'X'. For instance, a SKIP event requires the coordinates of the spanning intron in the exon-excluding isoform to precisely match the far ends of the two flanking introns in the exon-including isoform. An XSKIP event would simply require that the two flanking exons on each side of the skipped exon overlap. More details on the specific definitions employed can be found here.

The second program, extract-as-fpkm, calculates the FPKM of each event from those of transcripts harboring the event in a given sample, (optionally) allowing for a margin of error at the boundaries of the exons and introns.

Lastly, the script collect-fpkm collects the FPKM event values for all RNA-seq samples, and calculates and compares splicing ratios across samples. The results can be used to observe trends in the dynamics of AS profiles and select promising candidates for laboratory testing, but there is yet no rigorous statistical testing to assess their significance. We plan to add such a component in a future release.

### Download and installation procedure
https://ccb.jhu.edu/software/ASprofile/ASprofile.tar.gz

    Download and unpack the gzipped tar file ASprofile.tar.gz.

            gunzip < ASprofile.tar.gz | tar -xvf -

The tar will unpack into a directory named ASprofile.[version].  Make that directory current.

            cd ASprofile.*

Follow the instructions in the COMPILING file, included, to compile. 