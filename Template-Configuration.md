## Description
Our template needs some configuration which includes the following:
*  Projects that it contains
* Conditions for project creation
* Conditions for databases
* IDE configurations
* Command-line arguments

Configurations can be added by creating the **.template.config** folder in the root folder. **.template.config** folder contains following 3 files:
1. template.json
2. dotnetcli.host.json
3. ide.host.json

## template.json
Reference file: [template.json](https://github.com/NeoSOFT-Technologies/netcore3-1-template/blob/main/Content/.template.config/template.json)
Some of the important properties:
* sourceName: Should be the same as sln file name
* guids: GUIDs(right hand side ones) of each project to be created from sln file
* symbols: Project attributes that can be selected while creating the solution using this template which will be used for conditions within the solution
* sources: Contains modifiers for adding/removing projects based on attributes selected while creating the solution

## dotnetcli.host.json
Reference file: [dotnetcli.host.json](https://github.com/NeoSOFT-Technologies/netcore3-1-template/blob/main/Content/.template.config/dotnetcli.host.json)
This file is used to specify long names and short names for project attributes specified in template.json which can be used while creating the solution using dotnet cli.

## ide.host.json
Reference file: [ide.host.json](https://github.com/NeoSOFT-Technologies/netcore3-1-template/blob/main/Content/.template.config/ide.host.json)
This file is used to specify properties for project attributes specified in template.json which can be used while creating the solution from Visual Studio.

## References:
[Reference for template.json](https://github.com/dotnet/templating/wiki/Reference-for-template.json)