### In this section we create a route53 private hosted zone ,add a CNAME entry for the MySql Host.

To use private hosted zones, you must set the following Amazon VPC settings to true:
* enableDnsHostnames
* enableDnsSupport

_**Make sure the private VPC "DNS Resalution" and "DNS Hostnames" enables**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-42.jpg)

_**Using the Edit functionality enable the VPC "DNS Resalution" and "DNS Hostnames"**_ 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-43.jpg)

_**In AWS console click the Route53**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-36.jpg)

_**Click "Hosted Zones" and click "Create Hozted Zones"**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-37.jpg)

_**Create a private Hozted Zone . Add "local" as domain name,Select private hozted zone as type, select the private VPC and create.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-38.jpg)

_**Select the created private hozted zone click the "Go to Record Sets"**_  

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-39.jpg)

_**Click "Create Record Set" Add name as mysql, select type CNAME,value as MySQl host name "microservciesdbinstance.cglkqtm6hjv6.ap-southeast-1.rds.amazonaws.com" and click create.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-40.jpg)

_**By using Route53 now we have add a CNAME (mysql.local) for MySql host name**_
 
![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-41.jpg)

