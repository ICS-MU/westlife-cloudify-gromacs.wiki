The **OCCI CLI** tool is used to control the cloud and unfortunately, needs to be bootstrapped manually. Based  on chosen deployment type, it needs to be installed for

* standalone deployment, on the host alongside the **Cloudify CLI** (`cfy`)
* advanced deployment, on the **Cloudify Manager** host

# Install

## make

Gromacs blueprints come with the Makefile to simplify the deployment process. You can try to bootstrap the **OCCI CLI**  via target bootstrap-occi:

```
make bootstrap-occi
```

## RHEL/CentOS/Scientific Linux 7

```
yum install -y ruby-devel openssl-devel gcc gcc-c++ ruby rubygems
gem install occi-cli
```

## Debian/Ubuntu

```
apt-get install -y ruby rubygems ruby-dev
gem install occi-cli
```

## From repository

In case you have experienced any problems when installing via `gem` or if you prefer regular operating system packages, the [EGI provides OCCI CLI](https://appdb.egi.eu/store/software/rocci.cli/releases/) as part of their Application Database. You can find there package repositories for various Linux distributions and versions.

An example of installing from the CentOS 7.x repository:

```bash
# add repository definition
curl -o /etc/yum.repos.d/rocci-cli.repo \
    'http://repository.egi.eu/community/software/rocci.cli/4.3.x/releases/repofiles/centos-7-x86_64.repo'

# install via yum
yum -y install occi-cli
```

# Check

You can now check the OCCI tool is working:

```
occi --version
```