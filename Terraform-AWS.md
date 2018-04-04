![](https://github.com/mahuadasgupta/Terraform/blob/master/terraform-step1.png)               
<p align="center"><b>Welcome to the Terraform training</b><p>
 An infrastructure is  made up  of various components . a basic complete aws/azure infrastructure is made up of a VM,an attached storage, a virtual network card so that the VM is capable of communicate with external world through a physical media, a sub network so that the vm becomes part of a group, an ip address so that the VM can communicate using its logical media, a security group  so that the security rules can be applied to it inbound and outbound. Terraform is a tool for building, changing, and versioning infrastructure safely and efficiently.  Lets understand the basic of setting up a vm

1.  Steps1: create an AWS account free tier enabled one.
1.  Step2:  learn how to create a VM using  am existing AMI in AWS webUI( follow the session video).
1.  Step 3: Prepare for start and stop a VM using   AWSCLI.
* Using IAM create user with a credentials and make it member of  either EC2-Full-Access group( watch the session video)
* Install the AWSCLI in  training server or your own contianer.
>install awscli ![](https://github.com/mahuadasgupta/Terraform/blob/master/images/awscli-step1.png)
>aws configure:![](https://github.com/mahuadasgupta/Terraform/blob/master/images/awscli-step2.png)
>aws stop a running instance![](https://github.com/mahuadasgupta/Terraform/blob/master/images/awscli-step3.png)
>Verify in AWS Console![](https://github.com/mahuadasgupta/Terraform/blob/master/images/awscli-step4.png)
>aws start the stopped instance ![](https://github.com/mahuadasgupta/Terraform/blob/master/images/awscli-step5.png)
>Verify in AWS Console![](https://github.com/mahuadasgupta/Terraform/blob/master/images/awscli-step6.png)
1. Step4: install Terraform. Aws cli Api is basis of all infrastructure building tool offline. 
* infrastructure can be initially build ,
* infrastructure can be  modified.
* infrastructure can be versioned
To do so  lots of open source tool has been introduced  . One among the effective one is Terraform
  * download: wget https://releases.hashicorp.com/terraform/0.11.5/terraform_0.11.5_linux_amd64.zip?_ga=2.108216705.208519708.1522862329-542972336.1521581400
* Rename: mv terraform_0.11.5_linux_amd64.zip\?_ga\=2.108216705.208519708.1522862329-542972336.1521581400 * terraform_0.11.5_linux_amd64.zip
 * create a localterraform folder: mkdir /opt/ec2-infra
 * navigate to the folder: cd /opt/ec2-infra
 *  move the file to ec2-infra: mv /home/mahua/terraform_0.11.5_linux_amd64.zip .
 * unzip it :unzip terraform_0.11.5_linux_amd64.zip
* make it a system command:mv terraform /usr/sbin
* verify the terraform command
<Pre>
[root@mahuacontainer ec2-infra]# terraform
Usage: terraform [--version] [--help] <command> [args]

The available commands for execution are listed below.
The most common, useful commands are shown first, followed by
less common or more advanced commands. If you're just getting
started with Terraform, stick with the common commands. For the
other commands, please read the help and docs before usage.

Common commands:
    apply              Builds or changes infrastructure
    console            Interactive console for Terraform interpolations
    destroy            Destroy Terraform-managed infrastructure
    env                Workspace management
    fmt                Rewrites config files to canonical format
    get                Download and install modules for the configuration
    graph              Create a visual graph of Terraform resources
    import             Import existing infrastructure into Terraform
    init               Initialize a Terraform working directory
    output             Read an output from a state file
    plan               Generate and show an execution plan
    providers          Prints a tree of the providers used in the configuration
    push               Upload this Terraform module to Atlas to run
    refresh            Update local state file against real resources
    show               Inspect Terraform state or plan
    taint              Manually mark a resource for recreation
    untaint            Manually unmark a resource as tainted
    validate           Validates the Terraform files
    version            Prints the Terraform version
    workspace          Workspace management

All other commands:
    debug              Debug output management (experimental)
    force-unlock       Manually unlock the terraform state
    state              Advanced state management
[root@mahuacontainer ec2-infra]#
</pre>

