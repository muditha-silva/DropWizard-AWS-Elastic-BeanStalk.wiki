### AWS Environment configuration Steps.Each configuration step will be explain in detail.

* Create a private Virtual Private Cloud (VPC).
* Create three subnets inside the private VPC (usage one public subnet and two private subnets) .
* Assign an Internet gateway to public subnet via a routing table (Make the subnet public).
* Create security groups. Create a public security group and a private security group for the Relational Database Service (RDS) ,the RDS security group allows only inbound and outbound traffic from the public security group.
* Create a DB Subnet Group using the private subnets.
* Create a MySQl RDS instance using the DB subnet group and RDS security group.
* Using Route53 private hosted zone add a CNAME record for the MySql server host name.
* Create an EC2 instance inside the public subnet and make sure it can access the MySql server.
 
[Next Page (Create a private VPC)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/VPC-Configuration)
