This wiki is to be used for notes relating to the development of cath-tools.

cath-tools users are more likely to be interested in the documentation at [Read the Docs](http://cath-tools.readthedocs.io).

## Pages

 * [[cath-map-clusters|cath-map-clusters]]
 * [[cath-resolve-hits|cath-resolve-hits]]
 * [[cath-superpose|cath-superpose]]
 * [[Cluster Tool Notes|Cluster-Tool-Notes]]
 * [[Development|Development]]

## Short-term TODO

 * ~~Add dividers in `cath-superpose` and `cath-refine-align` options usage string.~~
 * In `cath-map-clusters`, sort out the very slow `cluster_domains::add_domain` in `seq_domains.insert(...)`.
 * Commit complete-linkage cluster code.
 * Complete work on [#2](https://github.com/UCLOrengoGroup/cath-tools/issues/2).
 * Expose refining options (`aln_glue_style`)
 * Add options for superposing on specified residues (Tolu)
 * [#49](https://github.com/UCLOrengoGroup/cath-tools/issues/49) ("Some pairs fail under cath-ssap that work with SSAP")
 * [#50](https://github.com/UCLOrengoGroup/cath-tools/issues/50) ("Some cath-ssaps work with --prot-src-files of PDB_DSSP but not PDB")
 * Consider eradicating these from the code:
    *  ` 1` occurrences of `using namespace boost::archive;`
    *  ` 1` occurrences of `using namespace boost::log::expressions;`
    *  ` 1` occurrences of `using namespace boost::log; // ***** TEMPORARY? *****`
    *  ` 2` occurrences of `using namespace boost::property_tree;`
    *  ` 4` occurrences of `using namespace boost::log::trivial;`
    *  ` 5` occurrences of `using namespace boost::test_tools;`
    *  ` 7` occurrences of `using namespace boost::math;`
    *  ` 8` occurrences of `using namespace boost::math::constants;`
    *  ` 9` occurrences of `using namespace boost::log;`
    *  `13` occurrences of `using namespace boost::program_options;`
    *  `19` occurrences of `using namespace boost::logic;`
    *  `21` occurrences of `using namespace boost::algorithm;`
    *  ` 1` occurrences of `using namespace gnuplotio;`
    *  ` 1` occurrences of `using namespace std::chrono; // ***** TEMPORARY? *****`
    *  ` 2` occurrences of `using namespace std; // ***** TEMPORARY *****`
    *  ` 6` occurrences of `using namespace std::chrono;`
