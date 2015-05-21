### Access the MySql server using a EC2 Instance

_**In AWS console click EC2**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-44.jpg)

_**Click Launch Instance**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-45.jpg)

_**Select the Amazon Linux and click next**_ 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-46.jpg)

_**Follow the Wizard**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-47.jpg)

_**Select the created private VPC for the "Network" ,Select the created public subnet for the "Subnet" and select Enable for "Auto-assighn Public IP"**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-48.jpg)

_**Follow the Step 4 and 5 with default options**_

_**Use the public security group we have created.**_ 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-49.jpg)


_**Follow the wizard and launch the EC2 instance. In the Review section of the Wizard make sure to use existing key pair or create a new key pair and download .(This is needed for ssh to the EC2 instance)**_

_**Click the "Instances" in EC2 dash board and select the EC2 instance. click the "Connect". Follow the instructions in the connect popup to SSh to the EC2 instance.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-50.jpg)

**Once SSH and remote connect to the EC2 instance using the command line console run the following commands.**

**Install the MySql client (depending on the Linux flavor use "yum" or "apt-get")**
* $ `sudo yum install mysql`

**Connect to MySql server using the RDS hostname or Route53 CNAME entry**
* $ `mysql -h<"hostname"> -u<"username"> -p<"password">`
* $ `mysql -hmysql.local -uroot -prootpassword`


![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-51.jpg)

**Run the SQL scripts resides in the `dropwizad-app/scripts` using the root user.**    
**Make sure you can connect to the development DB (phonebook) using the user name (phonebookuser) and password (phonebookpassword).**  
* $ `mysql -hmysql.local -uphonebook -pphonebookuser phonebook`  
If there is a permission issue check `mysql.user` table 

**This ends the AWS environment configuration steps needed.**

[Next (Create a docker image to deploy in Elastic BeanStalk)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/README.md#deploying-the-application-in-the-elastic-beanstalk-as-a-docker-image)

[Next (Deploy the docker image using AWS Elastic BeanStalk)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Deploy-the-Docker-image-using-AWS-Elastic-BeanStalk.)