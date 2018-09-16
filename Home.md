Welcome to the learning-terraform wiki!

|Command|Description |
|-------------|-------------|
|terraform init|initializes terraform by downloading provider modules|
|terraform apply|generates the execution plan and prompts for user input to proceed with execution|
|terraform show|shows the current state maintained in terraform.tfstate, terraform.tfstate stores the current state of the infrastructure with resource ids that allow it to manage the lifecycle of the resources|
|terraform destroy|destroys all the resources, it behaves as if all resources have been removed from the configuration file|
|terraform graph \| dot -Tsvg > graph.svg|generates a visual representation of either a configuration or execution plan. The output is in the DOT format, which can be used by GraphViz to generate charts|