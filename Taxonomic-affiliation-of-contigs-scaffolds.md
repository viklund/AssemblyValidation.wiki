Just notes for now.

Dependencies:
* Prodigal-2.6.2
    
Step by step:

    [mtop@albiorix hackathon]$ time prodigal -i 016-016536-data-polished_assembly.fasta -p meta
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
    DEFINITION      seqnum=1;seqlen=3612930;seqhdr="unitig_0";version=Prodigal.v2.6.2;run_type=Metagenomic;model="49|_Nostoc_azollae__    0708|B|38.5|11|1";gc_cont=38.40;transl_table=11;uses_sd=1
    FEATURES             Location/Qualifiers
     CDS             181..471
                         /note="ID=1_1;partial=00;start_type=GTG;rbs_motif=None;rbs_spacer=None;gc_cont=0.512;conf=64.00;score=2.50;cscore=7.38;sscore=-4.87;rscore=-1.19;uscore=-0.57;tscore=-3.12;"
    ...
    real    10m51.102s
    user    10m49.423s
    sys     0m0.424s
    [mtop@albiorix hackathon]$ 