# This is the Wiki page for the ExampleLoginApp

## Overall solution description
The solution utilizes Docker for application packaging and runtime. Jenkins is responsible of building and packaging the Java application into an Docker container via Maven and Bash. After packaging, Jenkins pushes the finished application container to Docker Hub and triggers docker-compose so that the container gets pulled and executed on the Swarm cluster. All external application bound traffic is handled through the Elastic Load Balancer and outbound traffic from the private subnets via the NAT gateway. User account verification e-mail relaying is handled through Sendgrid. The application data store is a regular MySql database running as standalone. 

## Network Topology diagram
![](https://www.lucidchart.com/publicSegments/view/d73b888b-ed9e-4387-b0b7-f6376b2c6a2d/image.png)

## Infrastructure development and deployment
Infrastructure on AWS is deployed via Chef, using the knife-ec2 plugin. This plugin enables to use a command line tool to quickly bootstrap a few VM-s via the AWS API. Local infrastructure development should be handled via Test-Kitchen. Some middleware like MySql and Docker are installed via cookbooks, other middleware images like Consul, Swarm and Tomcat are from DockerHub.

Knife-ec2 example:
`knife ec2 server create -N consul -x ec2-user -g sg-b2338ad7 -I ami-e1398992 -s subnet-c613fda2  -r 'role[consul]' --identity-file ../ssh-key


knife ec2 server create -N swarm_master1 -x ec2-user -g sg-b2338ad7 -I ami-e1398992 -s subnet-c613fda2  -r 'role[swarm_master]' --identity-file ../ssh-key

knife ec2 server create -N swarm_master2 -x ec2-user -g sg-b2338ad7 -I ami-e1398992 -s subnet-c613fda2  -r 'role[swarm_master]' --identity-file ../ssh-key

knife ec2 server create -N swarm_slave1 -x ec2-user -g sg-b2338ad7 -I ami-e1398992 -s subnet-c613fda2  -r 'role[swarm_slave]' --identity-file ../ssh-key

knife ec2 server create -N swarm_slave2 -x ec2-user -g sg-b2338ad7 -I ami-e1398992 -s subnet-c613fda2  -r 'role[swarm_slave]' --identity-file ../ssh-key
`

**Application Git Repo**: https://github.com/olivernaaris/tutorials
It's a fork from https://github.com/eugenp/tutorials with a few of my own modifications.