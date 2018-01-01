This wiki is to be used for notes relating to the development of cath-tools.

cath-tools users are more likely to be interested in the documentation at [Read the Docs](http://cath-tools.readthedocs.io).

## Pages

 * [[cath-map-clusters|cath-map-clusters]]
 * [[cath-resolve-hits|cath-resolve-hits]]
 * [[cath-superpose|cath-superpose]]
 * [[Cluster Tool Notes|Cluster-Tool-Notes]]
 * [[Development|Development]]

## Short-term TODO
 * ~~Make the error for running `cath-ssap` in `/` less ugly (warn and write alignment to `/tmp`)~~
 * ~~Replace `std::perror` with `std::strerror`~~
 * ~~Add dividers in `cath-superpose` and `cath-refine-align` options usage string.~~
 * ~~In `cath-map-clusters`, sort out the very slow `cluster_domains::add_domain` in `seq_domains.insert(...)`.~~
 * ~~Commit complete-linkage cluster code.~~
 * ~~Make `cath-superpose` etc fire up PyMOL by default~~
 * Add a complete-linkage clustering executable.
 * ~~Complete [#2](https://github.com/UCLOrengoGroup/cath-tools/issues/2), by exposing option.~~
 * ~~Expose refining options (`aln_glue_style`)~~
 * Add options for superposing on specified residues (Tolu)
 * [#49](https://github.com/UCLOrengoGroup/cath-tools/issues/49) ("Some pairs fail under cath-ssap that work with SSAP")
 * [#50](https://github.com/UCLOrengoGroup/cath-tools/issues/50) ("Some cath-ssaps work with --prot-src-files of PDB_DSSP but not PDB")
 * ~~Eradicate many `using namespace`s from the code~~
 * ~~Check `cath-map-clusters` on Pfam data~~
 * ~~Improve 'Cannot parse cluster membership [...]' messages in cluster/file/cluster_membership_file.cpp as encountered by CMC (ideally: include line number, include line, don't wrap in exception message).~~
 * ~~Add the [CMC sorting criteria](http://cath-tools.readthedocs.io/en/latest/tools/cath-map-clusters/#sorting-criteria-for-new-unmapped-clusters) to the usage in a "Detailed help" block~~
 * <sub> will leave for now </sub> ~~In CMC's "Skipping entry [...]" error message, consider adding a summary of (one of) the conflicting domains.~~
 * Add collapsing to CRH HTML
 * Draw figures for how CRH works
 * Write simple script for simple CRH video
 * Blog about superfamily superpositions

Post-tasks:
 * Update usages in docs
 * Do a release
 * Remove temporary binaries from my `~/bin` directory
 * Update `update/trunk/database/get_cath_tools_domain_defns_of_domain_ids.sql` and `update/trunk/database/get_cath_tools_domain_defns_of_superfamily.sql`