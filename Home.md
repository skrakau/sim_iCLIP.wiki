Welcome to the sim_iCLIP wiki!

In the following tutorial we will describe how to simulate iCLIP/eCLIP data starting from real RNA-seq data and _bona fide_ protein binding regions.
Additionally, non-specific binding of background proteins can be simulated using published background binding regions and random noise from RNA-seq data.


## Simulation of target-specific iCLIP-seq data

To simulate the data, we need real RNA-seq data, the corresponding reference sequence, and _bona fide_ binding regions for which we use PUM2 motif occurrences here:

    wget -O rna-seq.bam https://www.encodeproject.org/files/ENCFF000HGE/@@download/ENCFF000HGE.bam
    samtools index rna-seq.bam
    wget -O ref.hg19.fa.gz https://www.encodeproject.org/files/female.hg19/@@download/female.hg19.fasta.gz 
    gunzip ref.hg19.fa.gz
    wget -O pum2_motif_matches.bed https://github.com/skrakau/PureCLIP_data/blob/master/pum2_motif_matches/fimo.thresh0.01.intersectTranscript.d100.bed
Then we run the simulation with: 

    sim_iclip -nt 10 -bam rna-seq.bam -bai rna-seq.bam.bai -ref ref.hg19.fa -bs pum2_motif_matches.bed -out sim_iCLIP.bam -urc -fld examples/normal_mean165_sd50_tp20.txt
   
Currently, if no fixed fragment length is used for simulation, a file containing the fragment length distribution can be handed over with `-fld` (see examples/).
The parameter `-urc` causes the number of simulated crosslink sites within one binding region to be drawn from a uniform distribution, instead of using a fixed number.

## Simulation iCLIP-seq data containing target-specific and background binding 
[list of common background regions](https://github.com/phrh/BackCLIP/blob/master/CommonBackground/BackgroundTraining_19datasets.bed) ([[ Reyes-Herrera et al., 2015 | https://doi.org/10.1093/bioinformatics/btv442]])

    sim_iclip -nt 10 -bam rna-seq.bam -bai rna-seq.bai -ref ref.fa -bs 'PUM2_FIMO/fimo_matches/fimo.so.intersectTranscript.d100.final.bed' -out sim.bam -urc -fld examples/normal_mean165_sd50_tp20.txt -bbs 'backCLIP/BackgroundTraining_19datasets.so.intersectTranscript.d100.final.bed'

## Adding random noise from RNA-seq data

    samtools view -hb -s 0.01 rna-seq.bam > random_noise.bam
    samtools merge -f sim.with_noise.bam sim.bam random_noise.bam