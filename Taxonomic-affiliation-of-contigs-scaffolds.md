Just notes for now.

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


Testing also with extracting the aa-sequences. 


    [mtop@albiorix with_aa_output]$ time prodigal -i 016-016536-data-polished_assembly.fasta -p meta -o 016536_prodigal.out -a 016536.aa.fst