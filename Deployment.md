`Makefile` provides various targets to automate the standalone and Cloudify Manager serviced deployment. You don't need to deal with the `cfy` tool.

## standalone

* `make cfy-deploy` - deploy portal environment
* `make cfy-undeploy` - destroy portal environment

## Cloudify Manager

* `make cfm-deploy` - deploy portal environment
* `make cfm-undeploy` - destroy portal environment
* `make cfm-scale-out` - manually scale out worker nodes (+1)
* `make cfm-scale-in` - manually scale in worker nodes (-1)