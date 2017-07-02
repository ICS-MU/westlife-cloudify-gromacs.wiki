# Cloudify setup

## Cloudify tool

For any deployment, you need to have working **cfy** CLI tool. This tool can

* create and destroy standalone deployment,
* interact with the Cloudify Manager and trigger create, destroy or scale up/down of the deployment

### Install

#### RHEL/CentOS/Scientific Linux 7

```
yum install -y python-virtualenv pip
wget -O get-cloudify.py 'http://repository.cloudifysource.org/org/cloudify3/get-cloudify.py'
python get-cloudify.py -e ~/cfy --version 3.4.2
```

#### Debian/Ubuntu family

```
apt-get install -y python-virtualenv python-pip
wget -O get-cloudify.py 'http://repository.cloudifysource.org/org/cloudify3/get-cloudify.py'
python get-cloudify.py -e ~/cfy --version 3.4.2
```

### Check

The **cfy** tool should be installed into the Python environment inside the `~/cfy`. You have to first activate this environment by sourcing the file `~/cfy/bin/active`. Then you can check the tool is working.

```
source ~/cfy/bin/activate
cfy --version
```

The tool is properly deployed if you get a non-error output with Cloudify CLI version.

## OCCI tool

The deployment recipe is ready only for the cloud providers which support the OCCI API, targeting the EGI's [Federated Cloud](https://www.egi.eu/federation/egi-federated-cloud/). Tool **occi-cli** is used to control the cloud and needs to be installed manually

* for standalone use, on the same host you have **cfy** tool installed or
* for deployment via Cloudify Manager, on host running the Cloudify Manager

### Install

#### RHEL/CentOS/Scientific Linux 7

```
yum install -y ruby-devel openssl-devel gcc gcc-c++ ruby rubygems
gem install occi-cli
```

#### Debian/Ubuntu

```
apt-get install -y ruby rubygems ruby-dev
gem install occi-cli
```

### Check

You can check if the OCCI tool is available now.

```
occi --version
```