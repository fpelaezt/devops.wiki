### Infrastructure Automation

* Install CHEF SDK on my laptop
* Run an EC2 Instance with Redhat
* Connect via SSH and run the following command

`ssh -i Chef.pem ec2-user@54.200.86.70`
`curl https://omnitruck.chef.io/install.sh | sudo bash -s -- -P chefdk -c stable -v 2.0.28`

* Install VIM in EC2

`sudo yum install vim -y`

* Test recipe in the local machine
Create chef directory

`mkdir chef`

Create recipe

`file '/tmp/motd' do
  content 'hello world'
end`

Run the recipe

`mchef-client --local-mode hello.rb`