# Cluster Tool Notes

Consider implementing the algorithm for the S40 NR reps procedure (http://trac.cathdb.info/projects/cath/wiki/CathReleaseProtocol#Generatesingle-linkageS40repsabout6hours) that attempts to generate as many clusters as possible with no redundancy between reps.

Consider implementing a `MMSeqs` / `cd-hit` type clustering. Think about how to handle thresholds with reference to the way the `cd-hit`'s `-s` ("length difference cutoff") parameter works, ensuring the threshold isn't exceeded across any pair in the cluster.

TCluster usage is:
~~~
** TCluster ** (branch: trunk, r18998, compile time: 11:56:23 Sep 25 2017)

Performs single-linkage or multi-linkage clustering
Assumes that the input data file has one line per "link", that the entries in the line are delimited
by white space and that the first two entries are the names for the two items that are linked

When specifying columns, note that column 1 is the first column after the names

Usage:
TCluster [options] inputFile

Mandatory arguments to long options are mandatory for short options too.

 -l, --levels=LEVELVALS    Perform clustering at similarity levels LEVELVALS
                           LEVELVALS is in the format x1:x2:.. (eg 35:95:100)
 -o, --outputfile=OUTFILE  Write output to OUTFILE (note: a TCluster.log is also produced)
                           If no file is specified, STDOUT is used
 -a, --algorithm=ALGTYPE   Use the clustering algorithm ALGTYPE (SINGLE, MULTI or DIRECTED)
                           The default algorithm is DIRECTED
 -c, --column=COLNUM       Use column number COLNUM for similarity measure (DEFAULT VALUE: 1)                                                                               
 -t, --thresh=THRESHOLD    Ignore entries in which any column doesn't reach the corresponding value in THRESHOLD                                                            
                           THRESHOLD is in the format x1:x2:.. (eg 0:0:80)                                                                                                  
 -f, --format=FORMAT       Output the results in the format FORMAT (SHORT or CATH)                                                                                          
                           The default format is SHORT                                                                                                                      
 -x, --excludecount        Exclude the final "count" level of classification                                                                                                
 -w  --withinclass=CLASSN  Prepend the classification CLASSN to each classification on output.                                                                              
                           CLASSN is in the format x1:x2:.. (eg 2:40:60:10)                                                                                                 
 -r  --rank=SORTCOLNUM     Sort the entries based on their properties (low to high)                                                                                         
                           For -m, this affects how the clusters are formed                                                                                                 
                           For -s and -d, it only affects the ordering/numbering                                                                                            
                           (see notes below on properties)                                                                                                                  
 -p, --props=PROPCOLNUMS   Include item properties in output                                                                                                                
                           (see notes below on properties)                                                                                                                  
 -n, --names=NAMESFILE     File to read list of names from (one line per name, name at start of line)                                                                       
                           Using a names file can help to reduce the total run time                                                                                         
                           An item is clustered if and only if its names appears in the names file so                                                                       
                           this can be used to add and/or remove entries to cluster                                                                                         
                           (see notes below on properties)                                                                                                                  
 -q, --quiet               Quiet (suppress warnings)                                                                                                                        

Notes on properties:
A "property" means some field that has a value for each item (rather than for each link).
Eg. in the case of sequence data, sequence length is an example of a property.
When a property columns are specified with --sort or --props, the behaviour is as follows:
 When using a names file      It is assumed that there is one item per line in the names file so only
                              the column(s) specified are read for property information.
 When not using a names file  There are two items per line in the input file so the property information is read from
                              the column(s) specified and from the column(s) immediately afterwards.
~~~