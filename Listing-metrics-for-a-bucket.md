A command to list metrics is handled by the metric_coverage FSM.  
This FSM uses a coverage plan to distribute a command across a set of VNodes and combine the results.  The results are merged into a btrie structure (to eliminate duplicates), which has performance comparable to ETS tables. 
A dalmatinerdb coverage plan is created based on the number of partitions as well as N and R values.  The query will proceed even if a fully covering set is not possible, in the case that some vnodes are not available due to handoffs or ring resizing.  The timeout of the operation is set to 5s, and often occurs when the cluster nodes have just come online.

## Remarks on the cost of the operation

Coverage queries are considered to be one of the most expensive operations, and are likened to full table scans in a relational database.  In order to better understand the cost involved, it is necessary to study possible correlations between cluster configuration and the latency (p99 quantile) for mputs and metric_list operations.  Profiling and sampling under haggar load(writes) and curl (list metrics) were used to provide information where possible.  These sample runs were done locally to ensure a controlled environment. In the case of async workers, the change was also verified on the "production" cluster.

Each metric vnode is responsible for handling the coverage command in its handle_coverage callback function.  A vnode keeps a metric store in memory for each bucket in its partition.  This metric store is used to list the metrics for a particular bucket.  In listing the metrics, the store has to examine the index file, which would already be resident in memory.  This index file stores metadata such as data sizes and points per file, as well as metric paths together with their corresponding position in the mstore data file.  If the metric store has not yet been loaded for a bucket, it needs to be created first, which may incur the overhead of reading from disk.  The data point values themselves do not seem to be read during the list metrics operation, as the index already contains this information. 

### Number of async workers
The assumption is that a Vnode is available to service both write and read commands in a reasonable amount of time, even under heavy write loads.  Typically, any blocking operation is captured in a closure which is asynchronously executed by a pooled async worker.  Should contention occur on the pool workers, increasing the size may yield better throughput.  Also, increasing the number of workers may allow for better CPU utilisation, with the exception of the case where context switching overhead is introduced.  However, this did not yield any perceived performance improvement when examining the p99 on the mput metric, or the p99 on the list_metrics metric statistic.

### Consistency parameters
Under high N and R values, the p99 latency time taken to service the list operations seemed to increase.  This is due to the coverage plan involving possibly remote nodes, and the associated costs in coordinating this operation.  

### Profiling operations
The metric store itself is relatively performant, and did not indicate bottlenecks. 
A possible hotspot involves the valid_ts function in the metric vnode, where up to 40% of a single mput operation may be sometimes be spent.  This involves querying a btrie for the lifetime of a bucket, which more often than not is set to the infinity atom.  Replacing this data structure with an orddict (more read performant), or hardcoding the atom itself did not increase performance by a significant amount. 

### Other remarks on configuration
Ring sizes were increased in order to create a more sparse distribution of Keys across partitions (assuming keys are uniformly distributed),  Theoretically, this could decrease the index file size and allow for faster construction of the metric store memory structures.  This had no effect on p99 put latency and seemed to increase the time taken to handoff data. Riak documentation suggests that there is no ideal partition to node ratio, with a good rule of thumb being 10-50 partitions per node. 

