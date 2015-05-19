### Create a RDS subnet group. This subnet group alone with the RDS security group will be utilized by the RDS MySql instance. 

_**In the AWS console click the RDS service**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-24.jpg)

_**In RDS dash board click**_ **"Subnet Groups"** _**and**_ **"Create DB Subnet Group"**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-25.jpg)

_**Give a name and a description. Select the private VPC we have created. Select the private subnet we have created in the previous step based on the availability zone it exist. (We have created the two private subnets in two availability zones in the previous subnet creation step). Click the "Add".**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-26.jpg)

_**Select the other private subnet we have created based on the availability zone. And add it.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-27.jpg)

_**Once the subnets are added create the DB subnet group by clicking the "Create"**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-28.jpg)

[Next Page (Launch MySql DB instance)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Create-MySql-RDS-DB-Instance)