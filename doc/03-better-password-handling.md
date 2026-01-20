# Better Handling of Passwords

In our current release pipeline, usernames and passwords are stored in plain text, which is not an ideal practice. How can we address this issue in Azure DevOps?

## The Big Picture

You are already familiar with *variables* in YAML pipelines. While in theory, you could pass passwords through a variable, it is not necessarily a solution:

* Although the password is removed from the source code...
* ... it doesn't mean that passing passwords this way is secure.
  * No encrypted storage
  * Potential visibility in logs

However, you can set up a *variable group* under the "Library" section.

* Here, you can store various pieces of information:
  * Public information (server names, usernames, etc.)
  * Secret information (passwords, etc.) - for this, enable the "lock" icon
* *Variable groups* can be secured:
  * Which pipelines can use them or not
  * Which users can view or modify the groups
  * Whether approvals/checks are required before using variables from a group (similar to approvals and checks in pipelines)
* You can attach the group to your pipeline, making all the information from the variable group available as variables within your pipeline.

As a rule of thumb, start with a *variable group* per (deployment) environment.

## Task

Create a new *variable group* under the "Library" section (Pipelines -> Library). Set the following values:

* The database deployment username (`student`)
* The database deployment password (`<<FILL IN PASSWORD OF ADMIN SQL USER >>`)

Now, replace the usernames and passwords in the pipeline with references to variables from the *variable group*.

Once this is working, also include the server and database names in the *variable group*.

For more information about the syntax, refer to [https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/variables-group?view=azure-pipelines](https://docs.microsoft.com/en-us/azure/devops/pipelines/yaml-schema/variables-group?view=azure-pipelines).

## Going Further: Azure Key Vault

You can also link a *variable group* to Azure Key Vault.

* You select which *secrets* you want to link from Azure Key Vault.
* These secrets are then exposed as variables in the *variable group*.
* ...and can be used in your pipeline.

Set up Azure Key Vault with the SQL password (`<<FILL IN PASSWORD OF ADMIN SQL USER >>`) and ensure that it becomes available in the pipeline through a *variable group*.

> ### One or Two Variable Groups per Environment?
>
> We mentioned earlier that as a rule of thumb, you could start with one variable group per environment.
>
> However, when you want to link a variable group to Azure Key Vault, you cannot store other variables there. So, you need to make a choice:
>
> * Store non-secret values in Azure Key Vault (to require only one *variable group* per environment)
> * Set up two variable groups per environment (one linked to Key Vault and the other with publicly readable values)
>
> The good news is that in your YAML pipeline, you can reference multiple *variable groups* one after another.

## Bonus: Taking it a Step Further - Securing Azure Key Vault

You can secure Azure Key Vault with a firewall:

![Key Vault Firewall - Disable Public Access](img/keyvault-firewall.png)

However, even though there is a checkbox for "Allow trusted Microsoft services to bypass this firewall," Azure DevOps is not considered one of these "trusted services". [And Microsoft does not seem to have an immediate solution](https://developercommunity.visualstudio.com/t/AzureDevops-dont-considerate-as-Micros/1189404).


Try to find a workaround for this.