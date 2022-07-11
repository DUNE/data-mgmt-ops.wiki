You can see the Rucio rules being created by following process

As dunepro log into dunesl7gpvm01.fnal.gov

```

cd rucio126_python3
. bin/activate
rucio list-rules --account=dunepro | grep :dc4

```

That should give a whole long list of rules complete with the time they were created.

It should also be possible to do this via the webui-rucio-dune.fnal.gov web UI but that is not functional 
at the moment.