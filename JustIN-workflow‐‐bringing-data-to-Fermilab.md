By default justIN workflows do not make a Rucio Rule to send their main datasets anywhere, although they once did and in theory could do so again.  These are the steps necessary to bring a such a workflow back to Fermilab, using for example workflow 2382.


1. Poll justIN workflow page to see if any workflows have recently finished.
https://justin.dune.hep.ac.uk/dashboard/?method=list-workflows&user_name=calcuttj%40fnal.gov&scope_name=&state=

(there's a filter button to filter on user, scope_name, and state).

2.  That above page shows that workflow 2382 has not yet finished but it eventually will.  The Rucio rules can be made while the workflow is still running.  https://justin.dune.hep.ac.uk/dashboard/?method=show-workflow&workflow_id=2382

3.  Look at the Output Patterns.  Do this by clicking on the stage number (1) in the workflow stages bar.  You get this:

https://justin.dune.hep.ac.uk/dashboard/?method=show-stage&workflow_id=2382&stage_id=1

The output patterns are about halfway down the page and look like this:

1	Rucio hd-protodune-det-reco:pdhd_keepup_cal_062024_2382	*keepup.root	2592000	False
2	Rucio hd-protodune-det-reco:calcuttj_keepup_cal_cal_062024_ntuple_2382	*hists.root	2592000	False


So there are two types of datasets created:  The overall datasets and the per-rse data sets.
In this case:
Overall use's.

 hd-protodune-det-reco:calcuttj_keepup_cal_cal_062024_ntuple_2382
 hd-protodune-det-reco:pdhd_keepup_cal_062024_2382                

Right now just one for each output pattern.. in future versions of justIN they will be subdivided in chunks of 10000 files each and have another index.  By default they do not have any rules defined on them.

Then there are the per-RSE data sets, these do have rules defined on them and are what is responsible for holding all the files on the RSE on which they were written until such time as we make the rule to bring the overall RSE back.

| hd-protodune-det-reco:w2382s1p1-CERN_PDUNE_EOS                   | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_CERN_EOS                    | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_ES_PIC                      | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_FR_CCIN2P3_DISK             | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_IN_TIFR                     | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_IT_INFN_CNAF                | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_UK_LANCASTER_CEPH           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_US_BNL_SDCC                 | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-DUNE_US_FNAL_DISK_STAGE          | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-FNAL_DCACHE                      | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-FNAL_DCACHE_STAGING              | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-FNAL_DCACHE_TEST                 | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-MANCHESTER                       | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-NIKHEF                           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-PRAGUE                           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-QMUL                             | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-RAL_ECHO                         | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-RAL-PP                           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-SURFSARA                         | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p1-T3_US_NERSC                      | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-CERN_PDUNE_EOS                   | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_CERN_EOS                    | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_ES_PIC                      | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_FR_CCIN2P3_DISK             | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_IN_TIFR                     | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_IT_INFN_CNAF                | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_UK_LANCASTER_CEPH           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_US_BNL_SDCC                 | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-DUNE_US_FNAL_DISK_STAGE          | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-FNAL_DCACHE                      | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-FNAL_DCACHE_STAGING              | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-FNAL_DCACHE_TEST                 | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-MANCHESTER                       | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-NIKHEF                           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-PRAGUE                           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-QMUL                             | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-RAL_ECHO                         | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-RAL-PP                           | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-SURFSARA                         | DIDType.DATASET |
| hd-protodune-det-reco:w2382s1p2-T3_US_NERSC                      | DIDType.DATASET |


These are created with lifetime of a month so you have to do something within a month after the workflow is started.
I note that these are creating much cruft within rucio/metacat and we should develop a garbage collection project to not only delete these files off of disk but also the metacat/rucio datasets that contained them. 

So to retrieve the two sets of overall rses
do the following commands


rucio add-rule --account=dunepro 

 rucio add-rule  --account=dunepro hd-protodune-det-reco:pdhd_keepup_cal_062024_2382  1 DUNE_US_FNAL_DISK_STAGE
rucio add-rule --account=dunepro hd-protodune-det-reco:calcuttj_keepup_cal_cal_062024_ntuple_2382 1 DUNE_US_FNAL_DISK_STAGE

All of the steps could be automated..many of them at one point have been features in justIN and could be so again.

