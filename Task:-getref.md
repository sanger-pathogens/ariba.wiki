# Task: getref

This downloads a reference dataset from one of:

* [ARG-ANNOT](http://en.mediterranee-infection.com/article.php?laref=283%26titre=arg-annot).
  PMID: [24145532](http://www.ncbi.nlm.nih.gov/pubmed/24145532)
* [CARD](https://card.mcmaster.ca/).
  PMID: [23650175](http://www.ncbi.nlm.nih.gov/pubmed/23650175)
* [MEGARes](https://megares.meglab.org/)
  PMID: [27899569](http://www.ncbi.nlm.nih.gov/pubmed/27899569)
* [NCBI](https://www.ncbi.nlm.nih.gov/pathogens/isolates#/refgene/)
  BioProject: [PRJNA313047](https://www.ncbi.nlm.nih.gov/bioproject/?term=PRJNA313047)
* [plasmidfinder](https://cge.cbs.dtu.dk/services/PlasmidFinder/)
  PMID: [24777092](http://www.ncbi.nlm.nih.gov/pubmed/24777092)
* [resfinder](https://cge.cbs.dtu.dk//services/ResFinder/).
  PMID: [22782487](http://www.ncbi.nlm.nih.gov/pubmed/22782487)
* [VFDB](http://www.mgc.ac.cn/VFs/).
  PMID: [26578559](http://www.ncbi.nlm.nih.gov/pubmed/26578559)
* [SRST2](https://github.com/katholt/srst2)'s version of ARG-ANNOT.
  PMID: [25422674](http://www.ncbi.nlm.nih.gov/pubmed/25422674).
* [VirulenceFinder](https://cge.cbs.dtu.dk/services/VirulenceFinder/)
  PMID: [24574290](http://www.ncbi.nlm.nih.gov/pubmed/24574290).

If you use one of the above resources, please cite it.

## Usage

The usage is:

    ariba getref reference_name output_prefix

where `reference_name` is one of: `argannot`, `card`, `ncbi`, `megares`, `plasmidfinder`, `resfinder`,
`srst2_argannot`, `vfdb_core`, `vfdb_full`, `virulencefinder`.

For example, to download the CARD data:

    ariba getref card out.card

The output of `getref` is used as input to the task
[[`prepareref`|Task:-prepareref]].

Note: The ncbi option is only available from Ariba release v2.14.0.

## Options

For CARD and MEGARes you can use the option `--version` to download a specific version of the database. If not used, then the latest version will be downloaded.