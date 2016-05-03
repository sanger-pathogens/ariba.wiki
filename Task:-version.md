# Task: version

This outputs version information of ARIBA and its dependencies, then quits.
It will report any problems with the dependencies.

There are no options, just run it like this:

    ariba version

If all is well, the output should be similar to this:

<pre>
ARIBA version: 1.0.0

External dependencies:
bcftools    1.2 /usr/bin/bcftools
bowtie2 2.2.8   /usr/bin/bowtie2
cdhit   4.6 /usr/bin/cd-hit-est
gapfiller   v1-11_Final /usr/GapFiller_v1-11_linux-x86_64/GapFiller.pl
nucmer  3.1 /usr/bin/nucmer
r   3.0.2   /usr/bin/Rscript
samtools    1.2 /usr/bin/samtools
spades  3.6.0   python2 /usr/bin/spades.py
sspace  Basic_v2.0_linux    /usr/bin/SSPACE-BASIC-2.0_linux-x86_64/SSPACE_Basic_v2.0.pl

External dependencies OK: True

Python version:
3.4.0 (default, Apr 11 2014, 13:05:11)
[GCC 4.8.2]

Python packages:
ariba   1.0.0   /usr/local/lib/python3.4/dist-packages/ariba/__init__.py
openpyxl    2.2.3   /usr/local/lib/python3.4/dist-packages//openpyxl/__init__.py
pyfastaq    3.12.1  /usr/local/lib/python3.4/dist-packages/pyfastaq/__init__.py
pymummer    0.7.1   /usr/local/lib/python3.4/dist-packages/pymummer/__init__.py
pysam   0.8.3   /usr/local/lib/python3.4/dist-packages/pysam/__init__.py

Python packages OK: True

Everything looks OK: True
</pre>

