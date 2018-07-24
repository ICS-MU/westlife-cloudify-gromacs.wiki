**Important: The primary platform for the project is <u>CentOS 7</u>, only this one is tested and guaranteed to work. For the client side (`cfy` CLI), also the Debian/Ubuntu systems are documented, but you may experience problems with incompatible interpreters or library versions.**

Supported versions:

| Component                 | Version                   | OS         |
|---------------------------|---------------------------|------------|
| **Cloudify CLI (`cfy`)**  | 18.2.28 Community Edition | CentOS 7.x |
| **Cloudify Manager**      | 18.2.28 Community Edition | CentOS 7.x |
| **Gromacs portal**        |                           | CentOS 7.x |
| **Gromacs worker nodes**  |                           | CentOS 7.x |

# Deploy

Steps to deploy the Gromacs portal:

1. [Deployment Architecture](Deployment-Architecture)
2. Requirements:
   1. [Cloudify CLI](Cloudify-CLI)
   2. [Cloudify Manager](Cloudify-Manager) (**optional**, only for advanced deployment)
   3. one of host provisioners:
      1. [OCCI CLI](OCCI-CLI)
      2. [Host Pool](Host-Pool) service
   4. Access to [Gromacs portal source](https://github.com/ICS-MU/westlife-gromacs-portal). This code is not open source, request access with us. Approval by the original authors ([Alexandre Bonvin's lab](bonvinlab.org)) will be required.
4. [Setup security](Security)
5. [Repository structure](Repository-structure)
6. [Configuration](Configuration)
7. [Deployment](Deployment)
