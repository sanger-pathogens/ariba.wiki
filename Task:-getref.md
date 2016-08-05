# Task: getref

This downloads a reference dataset from one of:

* [argannot](http://en.mediterranee-infection.com/article.php?laref=283%26titre=arg-annot).
  PMID: [24145532](http://www.ncbi.nlm.nih.gov/pubmed/24145532)
* [CARD](https://card.mcmaster.ca/).
  PMID: [23650175](http://www.ncbi.nlm.nih.gov/pubmed/23650175)
* [plasmidfinder](https://cge.cbs.dtu.dk/services/PlasmidFinder/)
  PMID: [24777092](http://www.ncbi.nlm.nih.gov/pubmed/24777092)
* [resfinder](https://cge.cbs.dtu.dk//services/ResFinder/).
  PMID: [22782487](http://www.ncbi.nlm.nih.gov/pubmed/22782487)
* [VFDB](http://www.mgc.ac.cn/VFs/).
  PMID: [26578559](http://www.ncbi.nlm.nih.gov/pubmed/26578559)

If you use one of the above resources, please cite it.

## Usage

The usage is:

    ariba getref reference_name output_prefix

where `reference_name` is one of: `argannot`, `card`, `plasmidfinder`, `resfinder`, `vfdb`.

For example, to download the CARD data:

    ariba getref card out.card

The output of `getref` is used as input to the task
[[`prepareref`|Task:-prepareref]].
