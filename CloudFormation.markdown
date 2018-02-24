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

The file [EC2-Basic](https://github.com/fpelaezt/devops/CloudFormation/EC2-Instance-Basic-v1-0.yml) shows how to create an EC2 Instance (a KeyPair named devops01 must be created before) which uses a Public AMI "ami-03bf2e33".

* WordPress template

The file [WP-Template](https://github.com/fpelaezt/devops/CloudFormation/WordPress_Single_Instance.json) create an WordPress EC2 Instance with MySQL.

* VPC template
[Complete-VPCTemplate](https://github.com/fpelaezt/devops/blob/master/CloudFormation/VPC-Template.yml)
[CustomizeBasic-VPCTemplate](https://github.com/fpelaezt/devops/blob/master/CloudFormation/VPC-Basic.yml)




