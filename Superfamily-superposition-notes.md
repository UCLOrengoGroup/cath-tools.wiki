# Superfamily Superposition Notes


Recently, Natalie Dawson and I have been working on generating the superfamily superpositions for CATH v4.2.0. We'd like to tell you a bit about what we did, what improvements we've made and how you can use our tools to generate your own superpositions. Along the way, there should be plenty of ravishing pictures of proteins.

For the last few releases of CATH, I've been generating a superposition for each superfamily, containing all of its sequence representatives (from complete-linkage clusters at 35% sequence). We show images of each of these superpositions on the CATH superfamily pages (eg http://www.cathdb.info/version/latest/superfamily/3.30.1370.60/superposition) and provide a downloadable PyMOL script. We think these superpositions are a great way to get a sense of what a superfamily is all about. They often show a conserved structural core, even within superfamilies whose sequences have diverged hugely.

We generate these superpositions using `cath-ssap` and `cath-superpose`, two C++ programs from our [cath-tools](`cath-tools.readthedocs.io`) project. You can download executable cath-tools binaries from [here](https://github.com/UCLOrengoGroup/cath-tools/releases/latest).

The approach is to use `cath-ssap` to perform alignments between each of the pairs of domains and the use `cath-superpose` to glue these alignments together into a multiple alignment and generate a superposition from that. The key idea of `cath-superpose` is to exploit `cath-ssap`'s ability to identify structurally-conserved pairs of residues within the alignment and focus the superposition on those. This prevents structurally divergent regions from ruining the superposition and leads to really nice superpositions.

In this release, Natalie did the bulk of the work on generating the new superpositions, which allowed her to check that the documentation I'd left was comprehensive enough. We also used the process to fix some niggles and to improve things.



We used this as an opportunity to improve things.


http://www.cathdb.info/version/v4_0_0/molscript/3.70.10.10/L?colour=alignbow
http://www.cathdb.info/version/v4_1_0/molscript/3.30.1370.60/L?colour=alignbow
http://www.biochem.ucl.ac.uk/~ucbctnl/3.30.1370.60.ssap_rainbow_superposition.850.jpg
http://www.biochem.ucl.ac.uk/~ucbctnl/3.30.1370.60.light_refining.850.jpg


This allows us to colour along the alignment.



I've been working to make `cath-superpose` easier to use:
--do-the-ssaps



Handover

In 2017, I improved the handling of `HETATM` residues (such as `MSE` http://www.ebi.ac.uk/pdbe-srv/pdbechem/chemicalCompound/show/MSE) in `cath-tools` and added the ability to extract selected regions from full PDB files. This means we can now generate .

Previously have added
Including MSE residues

In related work, I've been working to include DNA, RNA, ligands etc from the PDB records in the superpositions.


We also worked to improve the orientation of the superpositions.

Orientation (shame that will change slightly due to 3f1aceb64510e486b78ae3b1c58398b8d15eec97 )
reduce fog


Trim images

Gravity


Future work

Rerender individual chains, domains 

Tighten (for this example image, I've also rendered it with PyMOL's ray trace done a cheeky ray trace which
--align-refining


Please try `cath-tools` out for yourself. Let us know what you think and star the GitHub repo if you find it useful.
