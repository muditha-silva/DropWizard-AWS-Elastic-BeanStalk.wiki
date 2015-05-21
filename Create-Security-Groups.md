### Create public security group and a private security group for Relational Database Service (RDS) 

_**VPC dash board Click**_ **"Security Group"** _**and Click**_ **"Create Security Group"**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-18.jpg)

_**Create a security group intended to use as a public security group.**_
_**Select the private VPC created.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-19.jpg)

_**Create a RDS security group intended to allow inbound and outbound traffic from the public security group.**_
_**Select the private VPC created.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-20.jpg)

_**Select the public security group "microServicesPublicSG". Click the "Inbound Rules" tab. Open SSH and HTTP ports for inbound traffic. Once completed click**_ **"Save"**.

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-21.jpg)


_**Select the RDS private security group "microServicesRDSSG". Click the "Inbound Rules" tab. Allow inbound traffic only from the public security group "microServicesPublicSG". Once completed click**_ **"Save"**.

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-22.jpg)

_**Click the "Outbound Rules" tab of the RDS security group. Allow outbound traffic from the public security group "microServicesPublicSG". Once completed click**_ **"Save"**.

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-23.jpg)

[Next Page (Create DB subnet group)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Create-a-DB-Subnet-Group-using-the-private-subnets)