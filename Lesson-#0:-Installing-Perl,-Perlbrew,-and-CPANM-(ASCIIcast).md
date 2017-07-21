Preferred way to manage Perl packages is to use Perlbrew. See https://perlbrew.pl/ for more details.

1. Install dependencies
    - Ubuntu
        ```shell
        sudo apt update
        sudo apt install --no-install-recommends curl perl bzip2 unzip gcc cpp make
        ```

**NOTE**: I prefer creating dedicated user (which will be used to run ZabbixDBA later) and installing everything to its home directory (so you can remove everything painless). Below steps are performed under `zdba` user.

2. Install Perlbrew.
```shell
\curl -L https://install.perlbrew.pl | bash
```

You'll see the message after installation. Follow its instructions.
```
Append the following piece of code to the end of your ~/.bash_profile and start a
new shell, perlbrew should be up and fully functional from there:

    source ~/perl5/perlbrew/etc/bashrc
```

3. Create separate Perl installation for our purposes
```shell
perlbrew install perl-5.26.0
```
You'll find it in `~/perl5/perlbrew/perls/perl-5.26.0` after installation.

4. Switch to an installation and set it as default
```shell
perlbrew switch perl-5.26.0
```

5. Install [cpanm](http://cpanmin.us/)
```shell
perlbrew install-cpanm
```

That's all, you're ready to go further. Now follow the instructions in my next screencast - [Lesson #1: Installation and Configuration](https://youtu.be/R0O2rmI_OVs)