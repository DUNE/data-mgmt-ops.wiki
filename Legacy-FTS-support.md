The legacy Fermi FTS servers protodune-fts-np04 and protodune-fts-np02 have now 
been decommissioned.. this page is only for historical reference now.


There are two production FTS servers (Fermi FTS)

protodune-fts-np04.cern.ch (for NP04) and protodune-fts-np02.cern.ch (for NP02)

In both cases the server is stopped and started from the np04data account.

Monitoring
CERN
http://protodune-fts-np04.cern.ch:8787/fts/status
http://protodune-fts-np02.cern.ch:8787/fts/status

FNAL VPN
http://protodune-ftslight7:8080/fts/status
http://protodune-ftslight7:8080/fts2/status

tunneled

http://127.0.0.1:8080/fts/status
http://127.0.0.1:8080/fts2/status

In both:  FTS is installed in 

~np04data/FTS/<hostname>/

To restart, there is stop_fts.sh and start_fts.sh both in /usr/local/bin



