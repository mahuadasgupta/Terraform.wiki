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
