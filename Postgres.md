

## Notes
* jdbc:postgresql://localhost:5432/test (lanID)
* jdbc:postgresql://localhost:5432/ohdsi (ohdsi/ohdsi)
 * ssh -N -L 5432:localhost:5432 ohdsi@ipaddress
 * /etc/postgresql/9.5/main$sudo vim pg_hba.conf
 * /etc/postgresql/9.5/main$sudo service poestgresql restart
* ifconfig

## Useful Links
* http://postgresapp.com
* http://stackoverflow.com/questions/18121666/connect-to-postgresql-database-in-linux-virtualbox-from-win7
 * switched to NAT and forwarded port 5432 in VirtualBox GUI
 * set listenadresses = '*' in postgresql.conf file
 * put host all all 10.0.2.1/24 md5 line in the pg_hba.conf file
 *"host all all 10.0.2.1/24 md5" with "host all all 0.0.0.0/0 trust" solved it.
* http://askubuntu.com/questions/549674/help-connecting-ubuntu-server-14-04-vm-postgres-to-postgresql-workbench-on-local
* https://linuxconfig.org/how-to-find-ip-address-on-linux