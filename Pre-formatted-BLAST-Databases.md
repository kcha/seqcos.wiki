# Pre-formatted BLAST Databases

Pre-formatted BLAST databases for NCBI UniVec and UniVec_Core (a subset of the full UniVec) are provided below. From
their [website](http://www.ncbi.nlm.nih.gov/VecScreen/UniVec.html):

    UniVec is a database that can be used to quickly identify segments within nucleic acid sequences which 
    may be of vector origin (vector contamination). Screening using UniVec is efficient because a large number
     of redundant subsequences have been eliminated to create a database that contains only one copy of 
    every unique sequence segment from a large number of vectors.

    In addition to vector sequences, UniVec also contains sequences for those adapters, linkers, and primers 
    commonly used in the process of cloning cDNA or genomic DNA. This enables contamination with these 
    oligonucleotide sequences to be found during the vector screen.

## Download

The UniVec database was downloaded from
<ftp://ftp.ncbi.nih.gov/pub/UniVec/> on **2011-10-28** and formatted to
BLAST databases using `makeblastdb.exe`. See their official README for more
info on UniVec and UniVec\_Core.

**They should be saved in the default BLAST database folder specified by
the environment variable BLASTDB (e.g. C:\\Program
Files\\NCBI\\blast-2.2.25+\\db)**.

-   UniVec: 
    - [zip](files/Pre-formatted_BLAST_Databases_UniVec.zip)
    - MD5: [83ca5bcc1541e0738909e8f217ffe7f1](files/Pre-formatted_BLAST_Databases_UniVec.md5)
-   UniVecCore:
    - [zip](filesPre-formatted_BLAST_Databases_UniVec_Core.zip)
    - MD5: [a40027190e545a8b47766d5f9b0dabdd](files/Pre-formatted_BLAST_Databases_UniVec_Core.md5)
