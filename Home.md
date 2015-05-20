# Welcome to the DropWizard-AWS-Elastic-BeanStalk wiki!

## This section will guide AWS environment configurations needed for the sample DropWizrd application to deploy as a docker image using AWS Elastic BeanStalk.

### Deployment Architecture 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/AWS-deployment-diagram.jpg)

Inside a private VPC create public subnet and a private subnet. The public subnet has made public by associating an Internet Gateway via a Route table.The EC2 instances which reside in the public subnet should utilize the public security group. This public subnet is used by the Elastic BeanStalk deployment. The RDS instances resides in the private subnet this should use the RDS security group. The RDS security group is configured in a way which allows only inbound and outbound traffic from the public security group.  
Using the Route53 private hosted zone add a CNAME entry for the RDS instance host name (`microservciesdbinstance.cglkqtm6hjv6.ap-southeast-1.rds.amazonaws.com`). By doing so we can use a meaningful host name (`mysql.local`) when connecting to MySql Server.

[Next Page (Step By Step Configuration)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Step-By-Step-Configuration)
 

