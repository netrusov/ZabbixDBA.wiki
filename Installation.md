1. Install OS packages:
    - Ubuntu
      ```
      apt-get install perl curl wget make gcc git
      ```
    - CentOS
      ```
      yum install perl curl wget make gcc git
      ```
    - Alpine (also see [Dockerfile](docker/base/Dockerfile))
      ```
      apk add --no-cache perl curl wget make gcc git libc-dev perl-dev
      ```

2. Install `cpanminus`:
```
curl -L https://cpanmin.us | perl - App::cpanminus
```

3. Clone repository
```
git clone https://github.com/anetrusov/ZabbixDBA /opt/zdba
```

4. Install Perl packages:
```
cpanm --installdeps /opt/zdba
```
