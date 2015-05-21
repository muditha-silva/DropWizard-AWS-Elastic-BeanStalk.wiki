# Welcome to the DropWizard-AWS-Elastic-BeanStalk wiki!

## This section will guide AWS environment configurations needed for the sample DropWizrd application to deploy as a docker image using AWS Elastic BeanStalk.

### Deployment Architecture 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/AWS-deployment-diagram.jpg)

Inside a private Virtual Private Cloud (VPC), create public subnet and a private subnet. The public subnet has made public by associating an Internet Gateway via a Route table. Public security group and a private security group for Relational Database Service (RDS) have been created.The EC2 instances which reside in the public subnet should utilize the public security group. This public subnet is used by the Elastic BeanStalk deployment. The RDS instances resides in the private subnet this should use the RDS security group. The RDS security group is configured in a way which allows only inbound and outbound traffic from the public security group.  
Using the Route53 private hosted zone add a CNAME entry for the RDS instance host name (`microservciesdbinstance.cglkqtm6hjv6.ap-southeast-1.rds.amazonaws.com`). By doing so we can use a meaningful host name (`mysql.local`) when connecting to MySql Server.

###In order to deploy the application please carryout the following Steps 

1.  Configure AWS deployment environment. [Follow the Link](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/AWS-Environment-configuration-steps)    
2.  Create a docker image to deploy in Elastic BeanStalk [Refer to README file Deploying the application in the Elastic BeanStalk as a Docker image section.](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/README.md#deploying-the-application-in-the-elastic-beanstalk-as-a-docker-image)  
3.  Deploy the docker image using AWS Elastic BeanStalk. [Follow the Link](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Deploy-the-Docker-image-using-AWS-Elastic-BeanStalk.)  


