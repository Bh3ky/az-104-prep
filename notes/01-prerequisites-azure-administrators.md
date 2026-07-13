# Prerequisites for Azure Administrators

## Introduction

**Objectives**:

- [ ] describe Azure Cloud Shell and the functionality it provides
- [ ] determine whether Cloud Shell meets the needs of the organisation
- [ ] recognise how to use Cloud Shell and persist files for multiple sessions. 

**Question: what is Azure Cloud Shell??**

- it is a browser-accessible command-line experience for managing Azure resources, including VMs, storage, and networking.

Azure Cloud Shell provides cloud storage to persist files such as SSH keys, scripts, and more.  this let's us access important files between sessions and with different machines.
    - can also the Cloud Shell editor to make changes to files, such as scripts, that are saved into this cloud storage directly from the Cloud Shell interface.

**Azure Cloud Shell Functionality**

- different options for accessing Azure Cloud Shell:

    1. direct link shell: [dot]azure[dot]com
    2. azure portal
    3. core snippets on Microsoft Learn

When opening a Cloud Shell session, a temporary host is allocated to our session. this VM is preconfigured with the latest versions of PowerShell and Bash.

- NB: terminates after 20 minutes of inactivity. 

When using Cloud Shell, to run scripts or use files for different actions we can persist these file on Cloud Shell by using the Azure CloudDrive.

- Cloud Shell allows us to map an Azure Storage File Share (tied to a specific region). 
- to edit the scripts hosted on the CloudDrive or File Share, we can use the Cloud Shell editor with a command `code`

```bash
code temp.txt`
```

### Cloud Shell tools

| Category    | Name      |
| ---         |  ---      |
| Linux tools | bash, zsh, tmux, dig |
| Azure tools | Azure CLI, AzCopy, Azure Functions CLI, Service Fabric CLI, Batch Shipyard, blobxfer |
| Azure editors | code (Cloud Shell editor), vim, nano, emacs |
| Source control | git |
| Build tools | make, maven, npm, pip |
| Containers | Docker Machine, Kubectl, Helm, DC/OS CLI |
| Databases | MySQL client, PostgreSql client, sqlcmd Utility, mssql-scripter |
| Other | iPython Client, Cloud Foundry CLI, Terraform, Ansible, Chef Inspec, Puppet Bolt, HashiCorp Packer, Office 365 CLI |

## When you should use Azure Cloud Shell

We can use Azure Cloud Shell to:

- open a secure command-line session from any browser-based device
- interact with Azure resources without the need to install plug-ins or add-ons to the device
- persist files between sessions for later use
- use either Bash or Powershell to manage Azure resources
- edit files (such as scripts) via the Cloud Shell editor

When not to use Azure Cloud Shell:

- intend to leave a session open for more than 20 minutes for long running scripts or activities. (sessions disconnect without warning, which leads to the current state being lost).
- need admin permissions, such as sudo access, from within the Azure CLI or PowerShell environment.
- need to install tools that aren't supported in the limited Cloud Shell environment, but instead require an environment such as a custom virtual machine or container.
- need storage from different regions (need to back up and synchronize this content since only one region can have the storage allocated to Azure Cloud Shell).
- need to open multiple sessions at the same time. Azure Cloud Shell allows only one instance at time and isn't suitable for concurrent work across multiple subscriptions or tenants.