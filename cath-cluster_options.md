# cath-cluster notes

## TODO

 * Remove filtering on overlap > 80 and update tests
 * Enforce `--column` (&geq; 3); map `--column` from being offset 1 to offset 0

## Options

~~~
positional argument: links-file
  --links-infile
  --names-infile

  [required] --levels
  [required] --links-dirn CLOSENESS/DISTANCE
  --column                must be >=3
  --rank-cols

Cluster outputs:
  --clusters-to-file     (or '-' for stdout)
  --merges-to-file       (or '-' for stdout)
  --clust-spans-to-file  (only if one level of clustering) (or '-' for stdout)
  --reps-to-file         (only if one level of clustering) (or '-' for stdout)

Cluster outputs (hidden):
  --sorted-links-to-file (hidden)  (or '-' for stdout)
~~~

## Handling

 * Warn if no names file
 * Error if multiple levels and incompatible options
 * Warn if levels are not ordered

## TCluster notes

~~~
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
~~~
