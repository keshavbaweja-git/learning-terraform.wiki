Welcome to the learning-terraform wiki!

## Introduction
- Terraform is a tool to automate the creation and management of infrastructure resources like compute, storage and network by describing these resources in simple text based configuration files. The tool allows you to manage your **infrastructure as code**, which can be version controlled, reviewed and tested. This is highly desirable as setting up cloud infrastructure through web based portals is time consuming and error prone. 
- Terraform supports many major cloud infrastructure vendors, including but not limited to Amazon Web Services, Google Cloud Platform and Microsoft Azure.
- Terraform configuration files can be written in two formats
  - Terraform format which is human readable and supports embedded comments. Configuration file names end with ".tf".  
  - JSON format, configuration file names end with ".tf.json"
- Terraform has a modular architecture, plugins can be developed to extend the functionality of the tool.

## Installation
- Terraform is distributed as binary executable package for all major platforms including Windows, macOS and Linux. Please download the relevant package from [this page](https://www.terraform.io/downloads.html). 
- Unzip the download archive into a folder of choice and add this folder to PATH variable on your machine.

## Key Concepts
The code snippets below are in Terraform format.

### Provider
Provider refers to set of plugins required for interaction with APIs of infrastructure providers like AWS, GCP, Azure and others. When initialized, Terraform downloads plugins for all providers declared in configuration files. 

```
provider "<provider_name>" {
<attribute_name> = "<value>"
}
```

### Resource
Resource represents an infrastructure component to be managed. Resource types are specific to Providers. A resource can be configured by specifying values for various attributes it supports. 

```
resource "<resource_type>" "<resource_name>" {
<attribute_name> = "<value>"
}
```
### Resource Dependencies
Most of the resource types usually have dependencies on one or more other resources to function correctly. These dependencies can be implicit and be determined automatically by Terraform. For example, an Elastic IP address resource has a dependency on an AWS EC2 instance to which it is being assigned. In some scenarios, dependencies need to be explicitly specified in the configuration files. `depends_on` attribute should be used to explicitly specify dependencies.

Terraform creates resources in order based on resource dependency graph. 

### Input Variables
Terraform configuration files can be parameterized by using Input Variables. 

#### Defining Input Variables
```
variable "<variable_name>" {
default = "<default_value>"
}
```
#### Input Variables Types
1. String
2. List
```
variable "zones" {
default = ["ap-southeast-1", "ap-southeast-2"]
}
```
3. Map
```
variable "num_of_subnets" {
default = {
"ap-southeast-1" = "2"
"ap-southeast-2" = "1"
}
}
```

#### Assigning values to Input Variables
1. Command-line flag
```
terraform apply -var '<variable_name>=<variable_value>'
```
2. From a file
Terraform automatically reads input variable values from all files which are named `terraform.tfvars` or where file name matches the pattern `*.auto.tfvars`. 
Format of file for variable values
```
<variable_name> = "<variable_value>"
```
Files holding input variables can also be explicitly defined on Terraform command line and these files don't have to follow naming convention specified above. They will be automatically read by Terraform if they did!. This allows sensitive information to be maintained off version control.
`terraform apply -var-file="secret.tfvars"`

3. Environment Variable
For Terraform to read an input variable value for a variable named <variable_name> from an environment variable, define an environment variable with name as TF_VAR_<variable_name>

4. Default Value
Input variables can have a default value specified in the Terraform configuration file.

5. Console Input
`terraform apply` will prompt user to enter values of input variables interactively if they have been left unspecified. This is only applicable for input variables of type String.

## Key Commands 
|Command|Description|
|-------------|-------------|
|terraform init|initializes terraform by downloading provider modules|
|terraform apply|generates the execution plan and prompts for user input to proceed with execution|
|terraform show|shows the current state maintained in terraform.tfstate, terraform.tfstate stores the current state of the infrastructure with resource ids that allow it to manage the lifecycle of the resources|
|terraform destroy|destroys all the resources, it behaves as if all resources have been removed from the configuration file|
|terraform graph \| dot -Tsvg > graph.svg|generates a visual representation of either a configuration or execution plan. The output is in the DOT format, which can be used by GraphViz to generate charts. this command requires GraphViz to be installed on your machine|