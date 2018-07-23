The section describes how to deploy the **Cloudify Manager**. There are 2 ways - use preinstalled image (for KVM and Amazon EC2), or deploy all necessary components on your own existing CentOS 7.x host (virtual or physical machine, based on your preferences) with the installer.

We'll focus on the second way, as it gives you more control over the final deployment state. It's a 3 steps process.

1. Download and install the installer
2. Customize the installation
3. Install the **Cloudify Manager**

# Download installer

Download and install RPM package with the installer

```
wget http://repository.cloudifysource.org/cloudify/18.2.28/community-release/cloudify-manager-install-community-18.2.28.rpm
rpm -ivh cloudify-manager-install-community-18.2.28.rpm
```

If the URL isn't valid anymore, please check the available [downloads](https://cloudify.co/download/) for Cloudify Community.

# Configure

The configuration `/etc/cloudify/config.yaml` might be modified to meet your requirements on the deployment.

TBD private/public_ip
TBD user

## Security

Customizing the security parameters is necessary for the production deployment. Setting the password for administrator is a minimum for testing deployment.

* **manager.ssl_enabled**: true
* **manager.security.admin_username**: 'admin'
* **manager.security.admin_password**: (put secure password)
* **rabbitmq.username**: 'cloudify'
* **rabbitmq.password**: (put secure password)

### Certificates

If you have own SSL certificate you want to use, provide the paths in relevant parameters below:

* **ssl_inputs.external_cert_path**
* **ssl_inputs.external_key_path**
* **ssl_inputs.internal_cert_path**
* **ssl_inputs.internal_key_path**
* **ssl_inputs.ca_cert_path**
* **ssl_inputs.ca_key_path**
* **ssl_inputs.ca_key_password**

# Install Cloudify Manager

```
cfy_manager install
cfy plugins bundle-upload
```

# Validation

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