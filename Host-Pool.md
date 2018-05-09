The Host Pool is an inventory service with a configured list of pre-deployed running hosts available for the Cloudify deployments, and a deployment plugin for the standalone Cloudify and Cloudify Manager, which allocates the hosts from the inventory and returns back for the future reuse.

Use of the Host Pool with the Cloudified Gromacs **is experimental**. Service is used only to provide hostnames from the pool for the deployment, no other real connection parameters (user, password, SSH key) shouldn't be stored in the service and **also aren't taken from the service**, but provided in the inputs for the Cloudified Gromacs.

# Download

Service is deployed using the Cloudify blueprint.

```
mkdir cfy-hostpool
wget -O hostpool.tar.gz \
    'https://github.com/cloudify-cosmo/cloudify-host-pool-service/archive/1.2.tar.gz'
tar -xvf hostpool.tar.gz -C cfy-hostpool/ --strip-components=1
```

# Configure



```
cd cfy-hostpool/examples/local-blueprint/
```