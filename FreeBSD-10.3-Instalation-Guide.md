## Download
- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- FreeBSD 10.3: http://ftp-archive.freebsd.org/pub/FreeBSD-Archive/old-releases/ISO-IMAGES/10.3/FreeBSD-10.3-RELEASE-i386-dvd1.iso
#

## Create New Machine
- Name & Operation System: Compile Metin2 - FreeBSD 10.3
- Type: BSD
- Version: FreeBSD 32 bit

- Hardware:
- Ram: 50%
- Processors: 50%

- Hard Disk: 30 GB
- Hard Disk Type: VDI
#

## Configure Networking
1. Network -> Bridge Network Adapter: Realtek PCIe GbE Family Controller (yours)

## FreeBSD 10.3 Instalation
1. Run
2. Select FreeBSD.iso [Mount and Retry Boot]
3. Welcome [Install]
4. Keymap Selection: United States
5. Keymap Selection: Continue with us.kbd keymap
6. Set Hostname: metin2 [OK]
7. Distribution Select: *ports [OK]
8. Partitioning: Auto (ZFS)
9. Entire Disk
10. 
11. Partition Editor [finish] 
12. Confirmation: [Commit]
13. Network Configuration: [OK]
14. Network Configuration: Would you like to configure IPv4... [YES]
15. Network Configuration: Would you like to configure DHCP... [YES]
16. Network Configuration: Would you like to configure IPv6... [NO]
17. Network Configuration: [OK]
17. Network Configuration: 
18. Time Zone Selector: 7 Europe [OK]
19. Countries in Europe: 35 Poland [OK]
20. [YES] IPv4 DNS #2 8.8.8.8
21. Time & Date [Skip]
22. Time & Date [Skip]
23. System Configuration: [OK]
24. System Hardening: [OK]
25. Add User Accounts: [NO]
26. Final Configuration: [OK]
27. Manual Configuration: [YES]
28. ee /etc/ssh/sshd_config

#Port 22

Change To:

Port 22

#PermitRootLogin no

Change To:

PermitRootLogin yes

29. service sshd restart
30. remove freebsd.iso (because it will start again from instalation! )
31. run

# Instaling packages

### GCC48: ONLY ON FREEBSD 9.3
```bash
cd /usr/ports/lang/gcc48 && make install clean
```
- unselect [JAVA]

### GMAKE:
```bash
cd /usr/ports/devel/gmake && make install clean ALLOW_UNSUPPORTED_SYSTEM=yes
```
#

### MAKEDEPEND: unselect [DOCS]
```bash
cd /usr/ports/devel/makedepend && make install clean
```
#

### BOOST ALL: [JAM] [FREE PORTABLE]
```bash
cd /usr/ports/devel/boost-all && make install clean
```
#

### DEVIL: [UNSELECT ALL][UNSELECT EXAMPLES BUILD/DOCS]
```bash
cd /usr/ports/graphics/devil && make install clean
```
#

###  OPENSSL:
```bash
cd /usr/ports/security/openssl && make install clean
```
#

### MariaDB:
```bash
cd /usr/ports/databases/mariadb-client && make install clean
```
```bash
cd /usr/ports/databases/mariadb-server && make install clean
```
#

# MariaDB | MySQL - Secure Instalation
1. sysrc mysql_enable=YES; service mysql-server start
1.1 mysql_secure_installation
* enter
* Y	(set password radom generated) : yourpassword
* Y	(remove anonymous users)
* Y	(normally root should only be allowed to connect from lcoalhost)
* Y	(remove test database)
* Y	(reload privileges)

# Create User For MariaDB / MySQL
1. mysql -uroot -p
2. CREATE USER 'metin2'@'%' IDENTIFIED BY "yourpassword"; GRANT ALL PRIVILEGES ON *.* TO 'metin2'@'%' WITH GRANT OPTION; flush privileges; quit;