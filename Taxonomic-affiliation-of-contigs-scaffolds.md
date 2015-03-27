This page only contains my random notes for now. Documentation will be improved when things start working. 

Dependencies:
* Prodigal-2.6.2
    
Step by step:

    [mtop@albiorix hackathon]$ time prodigal -i 016-016536-data-polished_assembly.fasta -p meta -o 016536_prodigal.out
    -------------------------------------
    PRODIGAL v2.6.2 [February, 2015]         
    Univ of Tenn / Oak Ridge National Lab
    Doug Hyatt, Loren Hauser, et al.     
    -------------------------------------
    Request:  Metagenomic, Phase:  Training
    Initializing training files...done!
    -------------------------------------
    Request:  Metagenomic, Phase:  Gene Finding
    Finding genes in sequence #1 (3612930 bp)...done!
    ...
    real    10m51.102s
    user    10m49.423s
    sys     0m0.424s
    [mtop@albiorix hackathon]$ 


Testing also with extracting the aa-sequences from a bacterial contig: 


    [mtop@albiorix with_aa_output]$ time prodigal -i unitig_0.fst -p meta -o unitig_0.out -a unitig_0.aa.fst


... and a section of Homo sapiens chromosome 7:


    [mtop@compute-0-8 with_aa_output]$ time prodigal -m -i homo_sapiens_Cr7_short.fst -p meta -o hs_aa.out -a hs.aa.fst
    matsto@dna:~/project/BILS/hackathon/with_aa_output$ time blastp -query hs.aa.5-seq.fst -db /dbs/nr -out blastp.default.txt -num_threads 12 -outfmt '7 std qlen slen'