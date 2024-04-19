Legacy FTS Light has now been decommissioned, this page has just historical value now.



FTS-light legacy server is at np04-srv-024.cern.ch

Log into np04data account

cd FTS-light

Running process looks like this:

[np04data@np04-srv-024 bin]$ ps -ef | grep -i Mover
np04data 2451758       1  4 17:06 pts/34   00:00:39 python product/Mover.py -c config/np04-srv-024-combined.cfg -d

config files are in ~np04data/FTS-light/config

current one np04-srv-024-combined.cfg 

startup script is in ~np04data/FTS-light/bin

current one is 

run-fts-light-np04-srv-024-combined.sh

To restart

Kill the Mover process (above)

run the run-fts-light-np04-srv-024-combined.sh 

Monitoring at 
(local to cern) 

http://np04-srv-024.cern.ch:8100/fts-light-combined

Fermi VPN

http://protodune-ftslight7.cern.ch:8080/fts-light-combined

with ssh tunnel

http://127.0.0.1:8080/fts-light-combined

By default--FTS-light scans all 4 data directories of all four servers 
np04-srv-001 through np04-srv-004, disks /data0 through /data3 on each.
It is looking for a predetermined set of wild card file names.

