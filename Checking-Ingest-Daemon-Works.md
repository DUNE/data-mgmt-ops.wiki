The Ingest Daemon runs as the np04data user.  Currently on protodune-ftslight7.cern.ch.
All data management people have rights to log into this VM as root and as np04data.

Ingest daemon is installed in the /home/np04data/FTS-light/product_3.7.1 directory.
It does *not* auto-start on reboot right now
```

np04data 32191     1 12 Jun22 ?        2-02:13:03 python3 Mover.py -c mover.cfg -l /tmp/ingest-daemon.log

```

If it needs a restart

```

cd /home/np04data/FTS-light/product_3.7.1
nohup python3 Mover.py -c mover.cfg -l /tmp/ingest-daemon.log < /dev/null > ingest-daemon.out 2>ingest-daemon.err &

```
If you need to stop it, just kill the Mover.py process

Can verify the GUI is running by

* CERN:  http://protodune-ftslight7.cern.ch:8088/ingest-daemon
* FNAL:  http://protodune-ftslight7.cern.ch:8080/ingest-daemon
* Elsewhere:  http://127.0.0.1:8080/ingest-daemon

Look at the Charts section to see recent transfers.
note that the graphs show US time by default.

Logs are in the same working directory plus also in /tmp/ingest-daemon.log

If you look at the chart you will see it is not uncommon to have a bunch of red failed transfers
at 21:00 each night, this has been happening when the fts delegation expires.
We think we have this fixed now but will only find out at the next 21:00.
Syntax of how to do the delegation can be found in 

/etc/cron.d/get_ticket_np04data




