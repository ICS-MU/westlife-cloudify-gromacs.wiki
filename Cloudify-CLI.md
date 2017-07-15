For any deployment, you need to have working `cfy` CLI tool. This tool can

* create and destroy standalone deployment,
* interact with the Cloudify Manager and trigger create, destroy or scale up/down of the deployment

# Install

## make

```
make boostrap-cfy
```

## RHEL/CentOS/Scientific Linux 7

```
yum install -y python-virtualenv pip
wget -O get-cloudify.py 'http://repository.cloudifysource.org/org/cloudify3/get-cloudify.py'
python get-cloudify.py -e ~/cfy --version 3.4.2
```

## Debian/Ubuntu family

```
apt-get install -y python-virtualenv python-pip
wget -O get-cloudify.py 'http://repository.cloudifysource.org/org/cloudify3/get-cloudify.py'
python get-cloudify.py -e ~/cfy --version 3.4.2
```

# Check

The `cfy` tool should be installed into the Python environment inside the `~/cfy`. You have to first activate this environment by sourcing the file `~/cfy/bin/active`. Then you can check the tool is working.

```
source ~/cfy/bin/activate
cfy --version
```

The tool is properly deployed if you get a non-error output with Cloudify CLI version.