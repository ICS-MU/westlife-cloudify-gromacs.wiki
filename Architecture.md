Gromacs portal is deployed by the **Cloudify** on cloud providers which support the OCCI API. We are targeting the EGI's [Federated Cloud](https://www.egi.eu/federation/egi-federated-cloud/). **Cloudify** has two modes of use.

## Standalone

It's the *easiest way* how to deploy the Gromacs portal; you should start with that and move on the other if it doesn't meet your requirements. It allows only one-shot deploy and un-deploy of the Gromacs portal based on the configuration provided initially. It doesn't monitor the environment for crashed nodes or auto-scales (out/in) if the nodes are idling or busy. The deployment is static.

You only need to have following tools installed:

* **Cloudify** CLI (`cfy`)
* **OCCI** CLI (`occi`)

<img src="https://www.lucidchart.com/publicSegments/view/df3b6cd9-dbf7-4a6e-ba11-23340a2f4e09/image.png" width="500px"/>

## Cloudify Manager serviced

<img src="https://www.lucidchart.com/publicSegments/view/a154137e-353d-47dd-be98-76fee547c2a5/image.png" width="500px" />