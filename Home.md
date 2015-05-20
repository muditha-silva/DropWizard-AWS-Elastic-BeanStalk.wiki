# Welcome to the DropWizard-AWS-Elastic-BeanStalk wiki!

## This section will guide AWS environment configurations needed for the sample DropWizrd application to deploy as a docker image using AWS Elastic BeanStalk.

### Deployment Architecture 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/AWS-deployment-diagram.jpg)

Inside a private VPC create public subnet and a private subnet. The public subnet has make public by associating an Internet Gateway via a Route table. The EC2 instances which resides in the public subnet should utilizing the public security group. This public subnet is used by the Elastic BeanStalk deployment. The RDS instances resides in the private subnet this should use the RDS security group. The RDS security group is configured in a way which allows only inbound and outbound traffic from the public security group.

### AWS Environment configuration steps.Each configuration step will be explain in detail.

* Create a private VPC.
* Create three subnets inside the private VPC (usage one public subnet and two private subnets) .
* Assign an Internet gateway to public subnet via a routing table (Make the subnet public).
* Create security groups. Create a public security group and a Relational Data Serice (RDS) security group,the RDS security group allows only inbound and outbound traffic from the public security group.
* Create a DB Subnet Group using the private subnets.
* Create a MySQl RDS instance using the DB subnet group and RDS security group.
* Using Route53 private hosted zone add a CNAME record for the MySql host.
* Create an EC2 instance inside the public subnet and make sure it can access the MySql server.
 
[Next Page (Create a private VPC)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/VPC-Configuration)
