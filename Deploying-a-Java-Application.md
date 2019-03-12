## User Story
As a DevOps or release engineer, I want to create an Ansible playbook so that I can use it to deploy a Java application release to a target environment - local (VirtualBox), development, UAT, production or DR. 

## Acceptance Criteria
Given an environment name, application stack name, and a release version as parameters, I can checkout the playbook from the Git deployer repository and execute the playbook from a command line to deploy the application.

```console
$ cd ~/workspace/deployer
$ ansible-playbook -i inventories/<app_env>/hosts -u ubuntu --private-key=~/.ssh/id_rsa_ubuntu_<app_env> jar-deployer.yml -e "app_env=<app_env> app_name=<app_name> app_version=<#.#.#>" 
```
Where

> <app_env>: local|dev|qa|perf|uat|prod|dr  
> <app_name>: the application name, usually match with the artifact repository name  
> <app_version>: the semantic release version  


## Reference and Assumption


## Implementation
In the deployer repository,

1. Add a playbook, java-app-deployer.yml  
2. Add a role, java_app
3. Update the inventory hosts file and group_var as needed
 

## Testing


```console
$ cd ~/workspace
$ git clone git@github.com:openecs/vagrant.git
$ cd vagrant
$ vagrant up
```

```console
$ cd ~/workspace
$ git clone git@github.com:openecs/deployer.git
$ cd deployer/playbooks
$ ansible-playbook -i inventories/local/hosts -u vagrant --private-key=~/.ssh/id_rsa jar-deployer.yml -e "app_env=local app_name=iotms app_version=0.1.0"
```
