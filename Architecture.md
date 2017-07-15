Gromacs portal is deployed by the **Cloudify** on cloud providers which support the OCCI API. We are targeting the EGI's [Federated Cloud](https://www.egi.eu/federation/egi-federated-cloud/). **Cloudify** has two modes of use.

## Standalone

It's the *easiest way* how to deploy the Gromacs portal; you should start with that and move on the other if it doesn't meet your requirements. It allows only one-shot deploy and un-deploy of the Gromacs portal based on the configuration provided initially. It doesn't monitor the environment for crashed nodes or auto-scales (out/in) if the nodes are idling or busy. The deployment is static.

You only need to have following tools installed:

* **Cloudify** CLI (`cfy`)
* **OCCI** CLI (`occi`)

![](https://www.lucidchart.com/publicSegments/view/08d6326f-5fd0-440b-af38-f5df0cb4a3df/image.png)

## Cloudify Manager serviced


