Gromacs portal is deployed by a tool **Cloudify** on the cloud providers which support the OCCI API. We are targeting the EGI's [Federated Cloud](https://www.egi.eu/federation/egi-federated-cloud/). **Cloudify** has two modes of use.

## Standalone

It's the easiest way how to deploy the Gromacs portal; you should start with that and move on the other if it doesn't meet your requirements. It allows only one-shot deploy and un-deploy the Gromacs portal based on the configuration provided initially. It doesn't monitor the environment for crashed nodes or auto-scales (out/in) if the nodes are idling or busy. The deployment is static.

You only need to have installed:

* **Cloudify** CLI (`cfy`)
* **OCCI** CLI (`occi`)

## Cloudify Manager serviced