The Declaration Daemon for the Data Challenge 4 lives on protodune-fts-test7.cern.ch 
and runs as user "np04data". All data challenge operations personnel should be able to log into
this VM as root and as np04data.

The Declaration Daemon copies the file to the anticipated location in EOS where it will be stored by rucio.
It then declares to SAM, MetaCat, and Rucio in that order.  Once it has made the Rucio rule to 
send the file to Fermilab it won't do anything more.

It is configured to watch the dropbox /eos/experiment/neutplatform/protodune/dune/test/dropbox

It processes all files in said dropbox which have a data file and a json file.

It is installed in /home/np04data/declad/current (with current being a symlink to the running version).

```

np04data 14124     1  0 17:36 pts/1    00:01:55 python3 current/declad.py -c config/config.yaml -d

```
To kill it, just kill the declad.py process

To restart it

```

cd /home/np04data/declad/bin
./start.sh

```
The logs are all in the "logs" directory

State can be read from the web UI

* CERN. http://protodune-fts-test7.cern.ch:8089/declad/
* FNAL. http://protodune-ftslight7.cern.ch:8080/declad/
* Elsewhere http://127.0.0.1/declad (with ssh tunnel through lxplus)

If nothing is happening:
Check the logs, look for metacat errors

May need to do a metacat login (but note that one is done for you automatically once per day in cron)

```
export X509_USER_PROXY=/tmp/x509up_u102798
metacat -s https://metacat.fnal.gov:9443/dune_meta_demo/app -a https://metacat.fnal.gov:8143/auth/dune  auth login -m x509 dunepro 

```
If the above fails then metacat could be down, contact Igor Mandrichenko.
