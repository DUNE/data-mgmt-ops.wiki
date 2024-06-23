# Data Movement Operations 3x Daily Checklist

*  Look at Edinburgh FTS monitoring dashboard.  Check for FTS3 failures
* [Edinburgh FTS3 Dashboard](https://dune.monitoring.edi.scotgrid.ac.uk/app/dashboards#/view/6a95ab70-04da-11ef-b9ca-6fc4e3f16d60?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-3d,to:now)))

* Check for Ingest and Declaration Daemon failures 

* [Ingest Daemon Elasticsearch](https://dune.monitoring.edi.scotgrid.ac.uk/app/dashboards#/view/28002070-2f54-11ef-b9ca-6fc4e3f16d60?_g=(filters:!()))  

If failures are seen in these plots then follow instructions in [[Checking Ingest Daemon works]]

* [Declaration Daemon ElasticSearch](https://dune.monitoring.edi.scotgrid.ac.uk/app/dashboards#/view/c97984b0-2f53-11ef-b9ca-6fc4e3f16d60?_g=(filters:!())). 

If problems are seen in the Declaration Daemon follow instructions here [[Checking Declaration Daemon Works]].  In particular investigate if any files are quarantined.

* Check quota dashboard to see if anything is close to quota.  [Edinburgh Quota Dashboard](https://dune.monitoring.edi.scotgrid.ac.uk/app/dashboards#/view/6a95ab70-04da-11ef-b9ca-6fc4e3f16d60?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-3d,to:now)))

* Do following Metacat query:
<pre>
 metacat query --summary count 'files from dune:all where core.run_type=hd-protodune and core.file_type=detector and core.data_tier=raw and core.data_stream=physics and created_timestamp > 2024-06-19'
</pre>
Would be nice to incorporate this query into the dashboard.

* Check messages for completed JustIN keep-up workflows
> If there are any follow <this procedure>

* Check status of all rucio FNAL_DCACHE rules in flight that were created today, make sure none STUCK or SUSPENDED
<pre> 
rucio list-rules --account=dunepro | grep FNAL_DCACHE | grep -v OK | grep 'today's date'
</pre>

* Check the main FTS3 page. [CERN FTS3 Main Status Page](https://fts3-public.cern.ch:8449/fts3/ftsmon/#/?vo=dune&source_se=&dest_se=&time_window=6)

* Check the main Justin AWT Page, look for storage element failures.  [Justin AWT Testing Page](https://justin.dune.hep.ac.uk/dashboard/?method=show-workflow&workflow_id=2382)

* Check main Fermilab dCache page [Fermilab dCache pools ](https://fndca.fnal.gov:22880/pools/list/PoolManager//protoDUNEPools/spaces)
Check to make sure in the protoDUNE pools that we don't have a lot of precious files building up.
