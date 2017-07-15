# Cloudify

Gromacs deployment description for the Cloudify consists of 2 main files:

* **blueprint** `gromacs-blueprint.yaml.m4` - defines the cloud application architecture
* **inputs** `gromacs-inputs.yaml.m4` - provides configuration parameters for the blueprint

You can notice the `.m4` suffix. These files are processed right before the deployment by the accompanying `Makefile` and following files are generated for the particular deployment type: 

* for standalone, `cfy-gromacs-blueprint.yaml` and `cfy-gromacs-inputs.yaml`
* for advanced, `cfm-gromacs-blueprint.yaml` and `cfm-gromacs-inputs.yaml`

The repository directories:

* `collectors/` - provides the Torque plugin for the [Diamond](http://diamond.readthedocs.io/en/latest/) metrics collector
* `resources/` - tree with the [Puppet](https://puppet.com/) manifests
* `scripts/` - with helper script to interact with the [Puppet](https://puppet.com/)
* `types/` - contains additional blueprint definitions