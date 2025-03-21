# Introduction
This page is meant to track the various datasets that data management is tracking on their way to tape that are not fully there yet.
This will be for quick status in the DUNE Data Management meeting

# Raw data
Iceberg--have metadata on files , need to get ingestd working to read iceberg01

2x2 are likely to run some light injection runs but we don't know when exactly.

Trigger primitives from hd-protodune are all on tape but do they still need to be on disk?  
protodune conveners say yes, they will eventually analyze them.  open to a plan where all are not on disk at once.
Raise at CRAB.

hd-protodune TPC data sets in progress. Ana Paula has a set of draft metacat queries.. have to talk to Aaron.

NP02 top drift electronics now running still on legacy DAQ system, move to main system next month or so.
raw data doesn't need to go to tape until then.

NP04 cold box stuff coming soon.

# Pending Merges
fardet hd and vd from mc2023a runs. need to merge the reco2ana files.  Heidi's script should work, we can hadd them.
Gave a sample set of these to Ethan.  Appears that some of the rules went away but we should be able to recover.
 

# Completed productions


# Mostly-completed productions

hd-protodune-det-reco
datasets have been made for the calibana tuples, and sent to tape, but not yet for the keepup root files.
Some cleanup necessary for double rules and a few files not retired out of metacat.

# Productions in flight
fardet LE production--still need dataset URL for sample #14
6 files from sample 8 have damaged checksum at Manchester


# User datasets

Pantelis Melis

TMS stuff at NERSC--Steve in contact with Michael Dolce have given him instructions on how to make metadata.  Tammy says there may be another set of files out there other than these.

The weather* sam files that Matteo requested to copy to INFN.
