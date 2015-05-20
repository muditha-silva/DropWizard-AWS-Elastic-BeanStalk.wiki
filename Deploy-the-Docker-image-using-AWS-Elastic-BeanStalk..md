### Elastic BeanStalk deployment steps

**In AWS console click the `Elastic BeanStalk`**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb1.jpg)

**Click `Create New Application`**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb2.jpg)

**Enter `Application name` and a `Description` and click `Next`**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb3.jpg)

**Click `Create Web Server`**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb4.jpg)

**Follow the Wizard with default options**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb5.jpg)

**Select `Docker` as the deployment environment and `single Instance` as the environment type and click `next`** 

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb6.jpg)

**Click `Upload your own` and attach the .zip file. [Refer to Create a zip file to deploy in Elastic BeanStalk](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/README.md#create-a-zip-file-to-deploy-in-elastic-beanstalk) Click `Next'**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb7.jpg)

**Check the Availability of the URL and Click `Next`**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb8.jpg)

**Click `Create this environment inside a VPC`. By doing so the docker image will be up in our own VPC subnet.**
**Click `Next`**
![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb9.jpg)

**Select EC2 instance type as `t1-micro` and select a EC2 key pair for remotely connecting to this instance.**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb10.jpg)

**In the VPC configuration, Select the private VPC we have created, Click `Associate a Public IP Address`, Select the public subnet we have created inside the VPC, Select the correct public security group we have created. Click `Next`**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb11.jpg)

**Follow the Wizard and deploy the Docker image Click the `View Events` to view the deployment progress**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb12.jpg)

**Once the deployment completes Use the Elastic BeanStalk URL**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb13.jpg)

** Using the URL http://ELB Host Name/Swagger access the API services**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/elb15.jpg)