Gromacs portal is deployed by **[Cloudify](http://cloudify.co/)**, the cloud application orchestrator. The deployment is prepared for cloud providers which support the OCCI API. In the first place, we are targeting the EGI's [Federated Cloud](https://www.egi.eu/federation/egi-federated-cloud/). The deployment consists of 1 main portal node and set of worker nodes. There are 2 types of deployment, easy standalone one with basic functionality and advanced with auto scaling/healing features.

## Standalone

It's the *easiest way* how to deploy the Gromacs portal; you should start with that and move on the advanced if it doesn't meet your requirements. It allows only one-shot deploy and un-deploy of the Gromacs portal based on the initially provided parameters. It doesn't monitor the environment for crashed nodes or auto scale (out/in) if the nodes are idling or too busy. The deployment is static.

You only need to have following tools installed:

* **Cloudify CLI** (`cfy`)
* **OCCI CLI** on the same host

<img src="https://www.lucidchart.com/publicSegments/view/df3b6cd9-dbf7-4a6e-ba11-23340a2f4e09/image.png" width="500px"/>

## Advanced (serviced by Cloudify Manager)

Advanced deployment uses the **Cloudify Manager** to take care of the deployment. It deploys and un-deploys the virtual environment and continuously monitors the hosts regarding the availability and utilization. If a deployed host crashes, it can be automatically redeployed. Based on the provided limits, the environment can also auto scale - grow and shrink (scale out/in) to avoid the starving jobs and idling hosts.

For the advanced deployment, you need:

* **Cloudify CLI** (`cfy`)
* dedicated host for
  * **Cloudify Manager**
  * **OCCI CLI**

<img src="https://www.lucidchart.com/publicSegments/view/6c0aec08-88c5-403e-b379-7f350129d986/image.png" width="500px" />