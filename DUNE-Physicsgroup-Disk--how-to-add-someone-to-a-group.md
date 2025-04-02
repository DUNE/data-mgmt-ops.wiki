Once a new physics group has been created, these are the steps needed to add someone to the group.
Namely add someone to the extra unix group, add them to the compute resource with that unix group, 
and give them the extra FQAN.  Then once Ferry has done its thing, make a directory for them.

# Adding the user to the group

curl -sk --cert /tmp/x509up_u2904 --key /tmp/x509up_u2904 --capath /etc/grid-security/certificates --get --data-urlencode "username=pweather" --data-urlencode "groupname=dunebeam" --data-urlencode "grouptype=UnixGroup"  https://ferry.fnal.gov:8445/addUserToGroup

_`ferry-cli -e addUserToGroup --username=pweather --groupname=dunebeam --grouptype=UnixGroup `_

# Setting the user access to the compute resource with that group

curl -sk --cert /tmp/x509up_u2904 --key /tmp/x509up_u2904 --capath /etc/grid-security/certificates --get --data-urlencode "username=pweather" --data-urlencode "resourcename=dune" --data-urlencode "groupname=dunebeam"  https://ferry.fnal.gov:8445/setUserAccessToComputeResource

_`ferry-cli -e setUserAccessToComputeResource --username=pweather --resourcename=dune --groupname=dune beam`_


# Adding that FQAN to the user

curl -sk --cert /tmp/x509up_u2904 --key /tmp/x509up_u2904 --capath /etc/grid-security/certificates --get --data-urlencode "username=pweather" --data-urlencode "fqan=/dune/Role=Beam/Capability=NULL" --data-urlencode "unitname=dune" https://ferry.fnal.gov:8445/setUserExperimentFQAN

_`ferry-cli -e setUserExperimentFQAN --username=pweather --fqan=/dune/Role=Beam/Capability=NULL --unitname=dune`_

# making the directory

Only people who have privilege to log into dune-admin@dunegpvm01 can do this

ssh dune-admin@dunegpvm01
ifadmin-connect
cd /pnfs/dune/persistent/physicsgroups/dunebeam
mkdir pweather
chown pweather:dunebeam pweather

Then all further files under pweather:dunebeam will also be owned by pweather:dunebeam


Note that during business hours the password and group files of the dunegpvms are updated once an hour at the :30 point 
so the new group won't show up in the group list of the user won't show up until that point.  VOMS is updated
twice an hour at :00 and :30.


