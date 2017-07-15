Now, we'll describe how to setup the **Cloudify Manager**. You'll need **Cloudify CLI** (`cfy`) to have a working and a dedicated remote host.

# Download

Download and extract **Cloudify Manager** blueprints (deployment scripts) into `cfy-manager/`:

```
mkdir cfy-manager
wget -O manager.tar.gz \
    'https://github.com/cloudify-cosmo/cloudify-manager-blueprints/archive/3.4.2.tar.gz'
tar -xvf manager.tar.gz -C cfy-manager/ --strip-components=1
```

# Dedicated host

You need another RHEL/CentOS 7.x host accessible via SSH from your host with **Cloudify CLI** (`cfy`). Public key authentication is required for the new host, and you need to have your SSH private key available to the **Cloudify CLI**. Preferably, you create a new SSH key pair only for the **Cloudify Manager** deployment.

On the current host, run `ssh-keygen` and DON'T use any passphrase:
 
```
$ ssh-keygen -f id_rsa-cfy
Generating public/private rsa key pair.
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in id_rsa-cfy.
Your public key has been saved in id_rsa-cfy.pub.
The key fingerprint is:
bc:8f:6a:34:7a:09:7e:24:4b:91:bc:99:96:24:e5:8e root@cloud59b.cerit-sc.cz
The key's randomart image is:
+--[ RSA 2048]----+
|                 |
|    .            |
|   + .           |
|  . *  .         |
|   = *  S        |
|  E @ +  .       |
|   + B o.        |
|    + =  o       |
|     +... .      |
+-----------------+
```

On the new host, append content of just generated `id_rsa-cfy.pub` into `/root/.ssh/authorized_keys`.

Now check the SSH connection to the new host is working:

```
ssh -i id_rsa-cfy root@myhost.mydomain.com
```

# Blueprints

From previous steps, we have **Cloudify Manager** blueprints ready in the directory `cfy-manager/`. We'll use `simple-manager-blueprint.yaml` and `simple-manager-blueprint-inputs.yaml`, these are able to deploy on existing host.

We need to modify the `simple-manager-blueprint-inputs.yaml` to set the connection parameters for the new host. Please, edit the file and change following parameters appropriately:

* **public_ip**: (put remote host name or IP)
* **private_ip**: (put remote host name or IP)
* **ssh_user**: 'root'
* **ssh_key_filename**: (put absolute path to the SSH private key, e.g. `/root/cfy-manager/id_rsa-cfy`)
* **agents_user**: 'cfy'

# Deploy

We are now ready to setup the **Cloudify Manager** on the new host:

```bash
# (re-)initialize the Cloudify environment
cfy init -r

# bootstrap Cloudify Manager
cfy bootstrap --install-plugins \
    -i simple-manager-blueprint-inputs.yaml \
    -p simple-manager-blueprint.yaml
```

# Check

Successful bootstrap should finish with a similar message:

```
...
Bootstrap complete
Manager is up at myhost.mydomain.com
```

You can also check a state of the **Cloudify Manager** services by running `cfy status`, e.g.:

```
cfy status
Retrieving manager services status... [ip=myhost.mydomain.com]

Services:
+--------------------------------+---------+
|            service             |  status |
+--------------------------------+---------+
| InfluxDB                       | running |
| Celery Management              | running |
| Logstash                       | running |
| RabbitMQ                       | running |
| AMQP InfluxDB                  | running |
| Manager Rest-Service           | running |
| Cloudify UI                    | running |
| Webserver                      | running |
| Riemann                        | running |
| Elasticsearch                  | running |
+--------------------------------+---------+
```