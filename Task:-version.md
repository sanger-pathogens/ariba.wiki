# Task: version

This outputs version information of ARIBA and its dependencies, then quits.
It will report any problems with the dependencies.

There are no options, just run it like this:

    ariba version

If all is well, the output should be similar to this:

<pre>
ARIBA version: 2.0.0

External dependencies:
bcftools	1.3	/home/ubuntu/bin/bcftools
bowtie2	2.2.9	/home/ubuntu/bin/bowtie2
cdhit	4.6	/home/ubuntu/bin/cd-hit-est
cdhit2d	4.6	/home/ubuntu/bin/cd-hit-est-2d
mash	1.1	/home/ubuntu/bin/mash
nucmer	3.1	/usr/bin/nucmer
samtools	1.3	/home/ubuntu/bin/samtools

External dependencies OK: True

Python version:
3.5.1+ (default, Mar 30 2016, 22:46:26)
[GCC 5.3.1 20160330]

Python packages:
ariba	2.0.0	/home/ubuntu/.local/lib/python3.5/site-packages/ariba/__init__.py
dendropy	4.1.0	/home/ubuntu/.local/lib/python3.5/site-packages/dendropy/__init__.py
pyfastaq	3.12.1	/home/ubuntu/.local/lib/python3.5/site-packages/pyfastaq/__init__.py
pymummer	0.7.1	/home/ubuntu/.local/lib/python3.5/site-packages/pymummer/__init__.py
pysam	0.9.1.4	/home/ubuntu/.local/lib/python3.5/site-packages/pysam/__init__.py

Python packages OK: True

Everything looks OK: True
</pre>

