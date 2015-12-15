A handoff is a transfer over the network of the keys and associated values from one cluster member to another cluster member. There are four types of handoffs that are supported in riak_core: 
- ownership
- hinted 
- repair
- resize. 

Of these, the most commonly encountered types are ownership and hinted.

Handoffs in DalmatinerDB
========================

This section uses [Basho's wiki page](https://github.com/basho/riak_core/wiki/Handoffs) on the same topic as a reference. Some notes are added concerning DalmatinerDB.

From the perspective of the "Source VNode"
------------------------------------------

For more information, read the [inline documentation here](https://github.com/dataloop/dalmatinerdb/blob/wip-documentation/apps/metric_vnode/src/metric_vnode.erl#L239). 

###### `handoff_starting/2`
The Metric VNode always returns true, allowing the handoff to proceed.

###### `is_empty/1`
The ETS cache and Metric IO worker are examined, to determine if any data is to be transferred.

###### `handle_handoff_command/3` (FoldFun variant)
The VNode is passed a [visit_fun/3](https://speakerdeck.com/mrallen1/building-distributed-applications-with-riak-core) and an opaque accumulator (used to keep track of the sockets and perform sync commands). The Metric VNode delegates the work to its Metric IO worker use this `visit_fun` to serialise and transfer data.  
The Metric IO worker uses the metric store (MStore) to get the data for the partition.  This data is aggregated into chunks.  Each chunk has the following structure: `{{Bucket, Metric}, [{Time, Value}]}`.
A chunk is marked as ready for transfer and passed to the `visit_fun` if one of the conditions are met:
* We have reached the handoff_chunk size limit (default is 10Mb)
* We have consumed all the metric values for a particular metric and are on to the next metric
* We have reached the end of the data for this partition.

###### `handle_handoff_command/3`
The Metric VNode will forward all commands received while in the handoff state to the new owner for processing.

###### `encode_handoff_item/2`
The `visit_fun` will invoke this callback on a chunk of data - the Metric VNode uses `term_to_binary/1` to serialise the chunk for transfer to the target VNode. The chunk has the following structure: Key = `{Bucket, Metric}`, Value = `[{Time, Value}]`.

###### `handoff_cancelled/1`
The Metric VNode does not undo any changes in the event that a handoff was cancelled.

###### `handoff_finished/2`
All the data has been transferred to the target VNode.

###### `delete/1`
After the handoff is finished, all data for the partition is deleted and the ETS tables are cleared.
 

From the perspective of the "Target VNode"
------------------------------------------

###### `handle_handoff_data/2`
The target Metric VNode deserialises the handoff data using `binary_to_term/1`.  It then folds over the list of Time/Value pairs, performing a put operation on every iteration of the fold.


Useful links 
------------
https://github.com/basho/riak_core/wiki/Handoffs
http://basho.com/posts/technical/understanding-riak_core-handoff/
https://github.com/rzezeski/try-try-try/tree/master/2011/riak-core-the-vnode