**Important: The primary platform for the project is <u>RHEL/CentOS 7</u>, only this one is tested and guaranteed to work. For the client side (`cfy` CLI), also the Debian/Ubuntu systems are documented, but you may experience problems with incompatible interpreters or library versions.**

Supported versions:

| Component                 | Version                 | OS              |
|---------------------------|-------------------------|-----------------|
| **Cloudify CLI (`cfy`)**  | 3.4.2 Community Edition | RHEL/CentOS 7.x |
| **Cloudify Manager**      | 3.4.2 Community Edition | RHEL/CentOS 7.x |
| **Gromacs portal**        |                         | RHEL/CentOS 7.x |
| **Gromacs worker nodes**  |                         | RHEL/CentOS 7.x |

# Deploy

Steps to deploy the Gromacs portal:

1. [Deployment Architecture](Deployment-Architecture)
2. Requirements:
   1. [Cloudify CLI](Cloudify-CLI)
   2. [Cloudify Manager](Cloudify-Manager) (optional, only for advanced deployment)
   3. [OCCI CLI](OCCI-CLI)
   4. access to [Gromacs portal source](https://github.com/ICS-MU/westlife-gromacs-portal)
4. [Repository structure](Repository-structure)
5. [Configuration](Configuration)
6. [Deployment](Deployment)