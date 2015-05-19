### Create a Route table

_**In VPC dash board click**_ **"Route Tables"** _**and click**_ **"Create Route Table"**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-12.jpg)

_**Give a name for the route table and select the private VPC**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-13.jpg)

_**Select the created Route Table, in the**_ **"Routes"** _**Tab click**_ **"Edit"**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-14.jpg)

_**Add Default Route entry.**_
_**Add the zero-address 0.0.0.0/0 As the**_ **"Destination"**
**Add the created Internet Gateway (dropWizardGW) As the** **"Target"** _**and Click**_ **"Save"**. _**This will assign the Internet Gateway to the route table.**_

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-15.jpg)

_**Associate the subnet to the Route Table and make the subnet public.**_
_**Select the route table entry. Click the**_  **"Subnet Associations"** _**tab.**_
_**Select the the subnet intended to be public and click**_ **"Save"**

![](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/blob/master/images/private-vpc-17.jpg)

_**By Following the above steps we have created a public subnet. This public subnet will be utilize by the Elastic Beanstalk for its deployment.**_

[Next Page (Create Security Groups)](https://github.com/muditha-silva/DropWizard-AWS-Elastic-BeanStalk/wiki/Create-Security-Groups)