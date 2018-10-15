Welcome to the intro-to-CloudFormation_AC wiki!

Cloud Formation Notes


CF syntax is in json and yaml

Intrinsic Functions:

A method that performs a function in the CF script and is executed at run time. 

Type of intrinsic functions:
- join
- get
- FindInMap
- Reference
- Substitute (used in user data param)


Input Paramenters

Specify Parameters and the name of service that you want to dynamically give a value to at CF run time. 

Pseudo Parameters:

A pseudo param is when a function or value is referenced inside cloud formation parameter. 


User Data:

This parameter in CF allows you to specify scripts (bash, shell, or python) that will run once the ec2 instance is started. The user data scripts must be encoded in Base64 in order to execute properly


ConfigSets


ConfigSets allow you to specify linux installation types (yum or apt) and the services and packages that need to be downloaded and installed once the ec2 has been provisioned

Helper Scripts are used in the user data section of CF

For example, a CFN-init script will have config sets in its helper scripts


Change Sets

Change Sets allow us to see what we impact changes to a CF script will have to the stack before the change is actually implemented. 

4 operations of Change Set

1. Create
2. View
3. Execute
4. Delete


Outputs

Allow you to make your templates reusuable by calling exisitng resources from your stack.