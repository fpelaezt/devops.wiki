### CloudFormation

A CloudFormation template has the following sintax

    ---
    AWSTemplateFormatVersion: "version date"
    Description:
      String
    Metadata:
      template metadata
    Parameters:
      set of parameters
    Mappings:
      set of mappings
    Conditions:
      set of conditions
    Transform:
      set of transforms
    Resources:
      set of resources
    Outputs:
      set of outputs

* EC2 template

The file [EC2-Basic](https://github.com/fpelaezt/devops/blob/master/CloudFormation/EC2-Instance-Basic-v1-0.yml) shows how to create an EC2 Instance (a KeyPair named devops01 must be created before) which uses a Public AMI "ami-03bf2e33".

* WordPress template

The file [WP-Template](https://github.com/fpelaezt/devops/blob/master/CloudFormation/WordPress_Single_Instance.json) create an WordPress EC2 Instance with MySQL.

* VPC Complete template: [Complete-VPCTemplate](https://github.com/fpelaezt/devops/blob/master/CloudFormation/VPC-Template.yml)

* You can find anothers CloudFormation templates in this link [Templates](https://github.com/fpelaezt/devops/blob/master/CloudFormation/)

### Automation project with embeded stacks

The following two templates show how to use cross-stack with is really helpful when do you want create a resource using an already existing resource. The first template has the neccesary configuration to deploy a functional VPC whit the following components
* 2 Public Subnet in differents AZ
* 2 Private SubnetIGW in differents AZ
* 1 PublicRoute
* 1 PrivateRoute
* Their corresponding SubnetRouteTableAssociation
* 2 NatGateway deployed into each AZ
* ExportParameters that is use for the as a input parameters for the second template.

Click in the following link [CustomizeBasic-VPCTemplate](https://github.com/fpelaezt/devops/blob/master/CloudFormation/VPC-Basic.yml)

At the end you should see in the CloudFormation console a message CREATE_COMPLETE

Now that you have created the network, you can start deploying EC2 instances in the VPC. The following template creates
* 1 Instances in the AZ
In order to successfully create this stack, you must assure that:
* The imageId is valid for your Region (ImageId: ami-864ce7fe) or change the AMI in the template
* A KeyPair called DevOps01 must exist or you can use your own and change the KeyName

Click in the following link to access the template [CustomizeBasic-InstancesTemplate](https://github.com/fpelaezt/devops/blob/master/CloudFormation/PopulateInstances2VPC.yml)




    






