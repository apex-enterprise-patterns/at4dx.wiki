# How To Setup Salesforce DX Scratch Org
## Create a DX Scratch Org
There are no special requirements with regards to the type of SalesforceDX scratch org needed to support this project.... just that one is created.

For the remainder of these instructions, we will assume that the your DX Scratch org alias is "myScratchOrg".
## Install All Frameworks
As mentioned elsewhere, this codebase is dependent on other open source frameworks.  These include:
* [FinancialForce's Apex Mocks Framework](#install-apexmocks)
* [FinancialForce's Apex Common Framework](#install-apex-common)
* [Force-DI Framework](#install-force-di)

Each of these must be installed before the source code from this project can be deployed to a scratch org.
### Install ApexMocks
### Install Apex Common
### Install Force-DI
You can install the [[Force-DI Framework|ForceDI-Framework]] project via the Salesforce DX CLI as shown below.  Using the SalesforceDX custom plugin ["shane-sfdx-plugins"](https://github.com/mshanemc/shane-sfdx-plugins) will be the simplest way to accomplish this. 

Execute the following commands on your scratch org:
~~~~
sfdx plugins:install shane-sfdx-plugins -u myScratchOrg
sfdx shane:github:package:install -g afawcett -r force-di -u myScratchOrg
~~~~
