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


## Testing



