###Some literature:#
#####Wang and Zhao. 2014. Characterisation and engineering of the adenylation domain of an NRPS-like protein: A potential biocatalyst for aldehyde generation.#
Good introduction, will help you understand the subject better. Rest is pretty technical.
http://www.ncbi.nlm.nih.gov/pubmed/24804152

#####Lilien et. al. 2004. Novel Ensemble Based Scoring and Search Algorithm for Protein Redesign, and its Application to Modify the Substrate Specificity of the Gramicidin Synthetase A Phenylalanine Adenylation Enzyme.#
First description of K* algorithm.
http://www.ncbi.nlm.nih.gov/pubmed/16108714

#####Chen et. al. 2009. Computational structure-based redesign of enzyme activity.#
K* applied.
http://www.ncbi.nlm.nih.gov/pubmed/19228942

#####Stachelhaus et. al. 1999. The specificity-conferring code of adenylation domains in nonribosomal peptide synthesis.#
Important paper: Determined A-domain residues responsible for specificity, in part through a phylogenetic approach. 
http://www.ncbi.nlm.nih.gov/pubmed/10421756

#####Rausch et. al. 2007. Phylogenetic analysis of condensation domains in NRPS sheds light on their functional evolution.#
Literature on phylogenetic analysis for the C domain, could be a direction we can look into.
http://bmcevolbiol.biomedcentral.com/articles/10.1186/1471-2148-7-78

All these papers and some additional ones are on the "Dry Lab Papers" folder on our Dropbox!

###Software#

####Starting with PyRosetta: Mutagenesis#
https://github.com/iGEMQueens/PyRosetta-Mutagenesis-/wiki

####Comprehensive PyMOL and PyRosetta tutorials#
http://www.pyrosetta.org/tutorials

####Protein Data Bank structure#
http://www.rcsb.org/pdb/explore/explore.do?structureId=1AMU

This is the crystal structure of an NRPS adenylation domain, with phenylalanine and AMP present in the binding pocket. If you download the .pdb file you can manipulate it with PyMOL and PyRosetta. Also in the link are the structures for the PHE and AMP ligands, which you can use if you follow the last link of the mutagenesis wiki.

###Progress#

-Loaded the A-domain structure with PyRosetta and added the PHE and AMP ligands from .params files.

-Following and getting familiar with the mutagenesis procedure and how it affects the energy score of the structure.

-I am planning to maybe practice my code by "recreating" Chen et. al.'s (2009) procedure of getting the Phe-specific domain to bind Leucine instead. I have to figure out how to add and position the Leu molecule as a ligand in the model, and afterwards replicate the paper's T278L/A301G mutation and see its energy score. (T278L = the Threonine in position 278 changed to Leucine, etc). I just want to see how this successful mutation will be represented and scored, and compare it with the wild-type Phe-binding structure.