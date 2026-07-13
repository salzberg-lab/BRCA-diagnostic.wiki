# BRCA diagnostic software<br>A computational diagnostic test for mutations in the human breast-cancer genes BRCA1 and BRCA2

## Overview

Here we provide a computational screening test that takes the raw DNA sequence data from aand BRCA2 genes. 
The system uses the very fast
[Bowtie](https://bowtie-bio.sourceforge.net/index.shtml)  alignment program to align all the reads
from a deeply-sequenced human genome in just a few hours. For each mutation that it finds, the
represents a template that can easily be modified to test for almost any known human genetic mutation.

## Obtaining the software

The software is released as perl source code, and is  
<a href="https://opensource.org/">OSI Certified Open Source Software<img src="https://upload.wikimedia.org/wikipedia/commons/c/c0/Osi_standard_logo.png" alt="OSI Approved" width="60"></a>

To download it, just [click here](ftp://ftp.ccb.jhu.edu/pub/software/brca_diagnostic.tar.gz).

After downloading, uncompress the distribution file by typing:
```
tar -xzf brca_diagnostic.tar.gz
```

A directory named 'brca_diagnostic/' will be created which contains the software, and other
supporting files. Please consult the README file in that directory for further information.

## Contact Information

You can contact us about the BRCA diagnostic software at: [mpertea@jhu.edu](mailto:mpertea@jhu.edu?subject=BRCA+diagnostic+software)

## References

Steven L Salzberg, Mihaela Pertea 
[Do-it-yourself genetic testing](https://genomebiology.com/2010/11/10/404) Genome Biology 2010, 11:404 (7 October 2010)


