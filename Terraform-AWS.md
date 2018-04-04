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
1. Step5: build a basic infrastructure 
* Terraform uses text files to describe infrastructure and to set variables. These text files are called Terraform configurations and end in .tf.
* The files loaded must end in either .tf or .tf.json to specify the format that is in use.
* create a file called /opt/ec2-infra/basic.tf , replace  the access_key secret_key
<pre>
provider "aws" {
  access_key = "ACCESS_KEY_HERE"
  secret_key = "SECRET_KEY_HERE"
  region     = "us-east-1"
}

resource "aws_instance" "basic" {
  ami           = "ami-1853ac65"
  instance_type = "t2.micro"
}
</pre>
![](https://github.com/mahuadasgupta/Terraform/blob/master/images/terraform-step3.png)
* terraform init
<pre>
 terraform  init

Initializing provider plugins...
- Checking for available provider plugins on https://releases.hashicorp.com...
- Downloading plugin for provider "aws" (1.13.0)...

The following providers do not have any version constraints in configuration,
so the latest version was installed.

To prevent automatic upgrades to new major versions that may contain breaking
changes, it is recommended to add version = "..." constraints to the
corresponding provider blocks in configuration, with the constraint strings
suggested below.

* provider.aws: version = "~> 1.13"

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
</pre>
* terraform apply: pass the value yes whenever its asked
<pre>
An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  + aws_instance.basic
      id:                           <computed>
      ami:                          "ami-1853ac65"
      associate_public_ip_address:  <computed>
      availability_zone:            <computed>
      ebs_block_device.#:           <computed>
      ephemeral_block_device.#:     <computed>
      get_password_data:            "false"
      instance_state:               <computed>
      instance_type:                "t2.micro"
      ipv6_address_count:           <computed>
      ipv6_addresses.#:             <computed>
      key_name:                     <computed>
      network_interface.#:          <computed>
      network_interface_id:         <computed>
      password_data:                <computed>
      placement_group:              <computed>
      primary_network_interface_id: <computed>
      private_dns:                  <computed>
      private_ip:                   <computed>
      public_dns:                   <computed>
      public_ip:                    <computed>
      root_block_device.#:          <computed>
      security_groups.#:            <computed>
      source_dest_check:            "true"
      subnet_id:                    <computed>
      tenancy:                      <computed>
      volume_tags.%:                <computed>
      vpc_security_group_ids.#:     <computed>


Plan: 1 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes
</pre>
<pre>
  ami:                          "" => "ami-1853ac65"
  associate_public_ip_address:  "" => "<computed>"
  availability_zone:            "" => "<computed>"
  ebs_block_device.#:           "" => "<computed>"
  ephemeral_block_device.#:     "" => "<computed>"
  get_password_data:            "" => "false"
  instance_state:               "" => "<computed>"
  instance_type:                "" => "t2.micro"
  ipv6_address_count:           "" => "<computed>"
  ipv6_addresses.#:             "" => "<computed>"
  key_name:                     "" => "<computed>"
  network_interface.#:          "" => "<computed>"
  network_interface_id:         "" => "<computed>"
  password_data:                "" => "<computed>"
  placement_group:              "" => "<computed>"
  primary_network_interface_id: "" => "<computed>"
  private_dns:                  "" => "<computed>"
  private_ip:                   "" => "<computed>"
  public_dns:                   "" => "<computed>"
  public_ip:                    "" => "<computed>"
  root_block_device.#:          "" => "<computed>"
  security_groups.#:            "" => "<computed>"
  source_dest_check:            "" => "true"
  subnet_id:                    "" => "<computed>"
  tenancy:                      "" => "<computed>"
  volume_tags.%:                "" => "<computed>"
  vpc_security_group_ids.#:     "" => "<computed>"
aws_instance.basic: Still creating... (10s elapsed)
aws_instance.basic: Still creating... (20s elapsed)
aws_instance.basic: Creation complete after 23s (ID: i-06ad7e637f94767bb)

</pre>
![](https://github.com/mahuadasgupta/Terraform/blob/master/images/terraform-step4.png)
* terminate a VM: pass the value yes whenever its asked
<pre>
[root@mahuacontainer ec2-infra]# terraform destroy
aws_instance.basic: Refreshing state... (ID: i-06ad7e637f94767bb)

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  - aws_instance.basic


Plan: 0 to add, 0 to change, 1 to destroy.

Do you really want to destroy?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes
</pre>
<pre>

aws_instance.basic: Destroying... (ID: i-06ad7e637f94767bb)
aws_instance.basic: Still destroying... (ID: i-06ad7e637f94767bb, 10s elapsed)
aws_instance.basic: Still destroying... (ID: i-06ad7e637f94767bb, 20s elapsed)
aws_instance.basic: Still destroying... (ID: i-06ad7e637f94767bb, 30s elapsed)
aws_instance.basic: Still destroying... (ID: i-06ad7e637f94767bb, 40s elapsed)
aws_instance.basic: Still destroying... (ID: i-06ad7e637f94767bb, 50s elapsed)
aws_instance.basic: Destruction complete after 51s

Destroy complete! Resources: 1 destroyed.
</pre>
![](https://github.com/mahuadasgupta/Terraform/blob/master/images/terraform-step5.png)