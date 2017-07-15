For any deployment type, you need to have a working **Cloudify CLI** (`cfy`). This tool can directly deploy and un-deploy standalone static virtual environment or interact with the **CLoudify Manager**, which takes care of the deployment itself.

# Install

## make

Gromacs blueprints come with the `Makefile` to simplify the deployment process. You can try to bootstrap the **Cloudify CLI** via target `bootstrap-cfy`:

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

The tool is properly installed if you get a non-error output with Cloudify CLI version.