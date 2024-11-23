# Download

- VirtualBox: https://www.virtualbox.org/wiki/Downloads
- FreeBSD 10.3: http://ftp-archive.freebsd.org/pub/FreeBSD-Archive/old-releases/ISO-IMAGES/10.3/FreeBSD-10.3-RELEASE-i386-dvd1.iso

# Create New Machine

1.0 Name & Operation System: Compile Metin2 - FreeBSD 10.3
1.1 Type: BSD
1.2 Version: FreeBSD 32 bit

2.0 Hardware:
2.1 Ram: 50%
2.2 Processors: 50%

3.0 HardDisk: 30 GB
3.1 Hard Disk Type: VDI

# Configure Networking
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

### GCC48:
- cd /usr/ports/lang/gcc48 && make install clean
- unselect [JAVA]

### GMAKE:
- cd /usr/ports/devel/gmake && make install clean ALLOW_UNSUPPORTED_SYSTEM=yes

### MAKEDEPEND:
- cd /usr/ports/devel/makedepend && make install clean

### BOOST ALL: [JAM] [FREE PORTABLE]
- cd /usr/ports/devel/boost-all && make install clean

### DEVIL: [UNSELECT ALL][UNSELECT EXAMPLES BUILD/DOCS]
- cd /usr/ports/graphics/devil && make install clean

### CRYPTOPP: [STATIC][THREADS][BUILD WITH MODERN GCC]
- cd /usr/ports/security/cryptopp && make install clean

###  OPENSSL:
- cd /usr/ports/security/openssl && make install clean

### MariaDB:
- cd /usr/ports/databases/mariadb-client && make install clean
- cd /usr/ports/databases/mariadb-server && make install clean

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