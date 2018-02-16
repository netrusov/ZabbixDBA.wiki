1. Clone repository
```
git clone https://github.com/anetrusov/ZabbixDBA /opt/zdba
```

2. Install Perl packages:
```
cpanm --installdeps /opt/zdba
```

3. Add `init.d` script
```
cp /opt/zdba/init.d/zdba /etc/init.d/zdba
chmod 0600 /etc/init.d/zdba
```

Note: review this file and configure variables properly if required.