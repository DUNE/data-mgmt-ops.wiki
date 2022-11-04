## Shell scripts to copy files and create metadata:
On np04-srv-002 and np04-srv-003.
In directory ~np04daq/dc4/bin
One copy each for "np02 coldbox bottom electronics", "np02 coldbox top electronics" and "protodune-hd mc"
Data files get put into /data0/dc4.

## Ingest daemon
For data challenge runs the ingest daemon is on protodune-ftslight7.cern.ch
At CERN can be accessed directly http://protodune-ftslight7.cern.ch:8088/ingest-daemon
Within Fermilab VPN can be accessed http://protodune-ftslight7.cern.ch:8080/ingest-daemon
(this is the NGINX server)
Via ssh tunnel from offsite cern/fermilab
ssh -l <username> lxplus.cern.ch -L 8080:protodune-ftslight7.cern.ch:8080
then http://127.0.0.1:8080/ingest-daemon

## Declaration daemon 
For data challenge runs the declaration daemon is on protodune-declad7.cern.ch
at CERN can be accessed directly http://protodune-declad7.cern.ch:8089/declad7/
on Fermi VPN can be accessed http://protodune-ftslight7.cern.ch:8080/declad7/
anywhere else via ssh tunnel as above
http://127.0.0.1:8080/declad7/

## MetaCat
https://metacat.fnal.gov:9443/dune_meta_demo/app/gui
much more documentation at https://metacat.readthedocs.io

## Rucio
rucio_host = https://dune-rucio.fnal.gov
auth_host = https://auth-dune-rucio.fnal.gov
webui_host = https://webui-dune-rucio.fnal.gov

Internal rucio monitoring https://landscape.fnal.gov/monitor/d/ngBq2aQmk/rucio-internal?orgId=1&from=now-6M&to=now&var-deployment=rucio_dune_okd




