### Create a MySql RDS DB instance using the subnet group and RDS security group

**This MySql DB instance is not publicly available. This is only available for the EC2 instances which are associate with the public security group inside the public subnet we have created.**

_**In RDS dashboard click "Instances" and "Launch DB Instances"**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-29.jpg)

_**Select MySql**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-30.jpg)

_**For the Multi A-Z deployment select "No". As the intention of this DB instance is to use for the development purpose. Click "Next".**_
 
![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-31.jpg)

_**For the DB Instance class select t2-micro and For the Multi A-Z deployment select "No". Provide master username and password. Follow the wizard by clicking the Next.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-32.jpg)
![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-33.jpg)

_**Select the private VPC,Based on the VPC select the subnet group,Select the RDS security group. Follow the wizrd and click "Launch the DB Instace".**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-34.jpg)

_**In the RDS dashboard click the "Instances". Select the MySql DB instance we have created.**_
_**In order to provision a DB instance it will take couple of minutes. Make sure the status of the DB instance is Available.**_
_**Notice the endpoint url,subnet group,security group.**_
 
![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-35.jpg)

**Now we have created our AWS environment. Using the Elastic BeanStalk we can deploy the DropWizad Application as a docker image inside the public subnet.**

[Next Page (Create CNAME for MySql Host)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Using-Route53-private-hosted-zone-add-a-CNAME-record-for-the-MySql-host)