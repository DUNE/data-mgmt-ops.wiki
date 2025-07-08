# Introduction
This page is meant to track the various datasets that data management is tracking on their way to tape that are not fully there yet.
This will be for quick status in the DUNE Data Management meeting

# Raw data
Iceberg--have metadata on files , need to get ingestd working to read iceberg01

2x2 are likely to run some light injection runs in July

Ping at CRAB again this month on hd-protodune trigger primitives.

hd-protodune TPC data sets:  Aaron has made the metacat sets.. rucio sets still not there,
have to figure out how to structure the rules on them.. also the question of why the conditions DB was not included
in the metacat queries that made those.

NP02 top drift electronics now running still on legacy DAQ system, move to main system next month or so.
raw data doesn't need to go to tape until then.

NP04 cold box stuff coming soon.

vd-protodune need to agree on the retention class of the test data they are taking now.

# Pending Merges
fardet hd and vd from mc2023a runs. need to merge the reco2ana files.  Heidi's script should work, we can hadd them.
Gave a sample set of these to Ethan.  Appears that some of the rules went away but we should be able to recover.
 

# Completed productions


# Mostly-completed productions

hd-protodune-det-reco
datasets have been made for the calibana tuples, and sent to tape, but not yet for the keepup root files.
Some cleanup necessary for double rules and a few files not retired out of metacat.

# Productions in flight
fardet LE reco 2.
Have to review the reco1 datasets from the fardet-LE, they have some missing files that are not in rucio.

BSM--Aaron made the first 60 TB dataset.
This is on tape, done.



# User datasets

Pantelis Melis

TMS stuff at NERSC--Steve in contact with Michael Dolce have given him instructions on how to make metadata.  Tammy says there may be another set of files out there other than these.

The weather* sam files that Matteo requested to copy to INFN.

files that Asa Nehm needs to bring back from NERSC
