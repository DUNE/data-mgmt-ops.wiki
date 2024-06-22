# Data Movement Operations 3x Daily Checklist

* Look at Edinburgh monitoring dashboards.
> Check for FTS3 failures
> Check for Ingest and Declaration Daemon failures
> Check quota dashboard to see if anything is close to quota.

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



