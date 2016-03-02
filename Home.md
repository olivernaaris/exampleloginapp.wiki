# This is the Wiki page for the ExampleLoginApp

## Overall solution description
The solution utilizes Docker for application packaging and runtime. Jenkins is responsible of packaging the application into an Docker container via Maven and Bash. After packaging, Jenkins pushes the finished application container to Docker Hub and triggers docker-compose so that the container gets pulled and executed on the Swarm cluster. All external application bound traffic is handled through the Elastic Load Balancer and outbound traffic from the private subnet via the NAT gateway. User account verification e-mail relaying is handled through Sendgrid. The application data store is regular MySql running as standalone. 

## Network Topology diagram
![](https://www.lucidchart.com/publicSegments/view/d73b888b-ed9e-4387-b0b7-f6376b2c6a2d/image.png)