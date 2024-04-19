You can see the Rucio rules being created by following process

As dunepro log into duneopsgpvm01

```

cd mcruciosam
. profile9.sh 
rucio list-rules --account=dunepro | grep hd-protodune:hd-protodune_

```

That should give a whole long list of rules complete with the time they were created.

