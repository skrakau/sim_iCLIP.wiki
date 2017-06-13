Welcome to the sim_iCLIP wiki!

## Simulation of target-specific iCLIP-seq data

    sim_iclip -nt 10 -bam rna-seq.bam -bai rna-seq.bam.bai -ref ref.fa -bs 'PUM2_FIMO/fimo_matches/fimo.so.intersectTranscript.d100.final.bed' -out sim.bam -urc -fld examples/normal_mean165_sd50_tp20.txt
   

## Simulation iCLIP-seq data containing target-specific and background binding 
[list of common background regions](https://github.com/phrh/BackCLIP/blob/master/CommonBackground/BackgroundTraining_19datasets.bed) ([[ Reyes-Herrera et al., 2015 | https://doi.org/10.1093/bioinformatics/btv442]])

    sim_iclip -nt 10 -bam rna-seq.bam -bai rna-seq.bai -ref ref.fa -bs 'PUM2_FIMO/fimo_matches/fimo.so.intersectTranscript.d100.final.bed' -out sim.bam -urc -fld examples/normal_mean165_sd50_tp20.txt -bbs 'backCLIP/BackgroundTraining_19datasets.so.intersectTranscript.d100.final.bed'

## Adding random noise from RNA-seq data

    samtools view -hb -s 0.01 rna-seq.bam > random_noise.bam
    samtools merge -f sim.with_noise.bam sim.bam random_noise.bam