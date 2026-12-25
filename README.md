# Three-Tier Web Application on AWS

Built in the Asia Pacific(Sydney) region (ap-southeast-2) using the AWS Console.

## Architecture
Internet → Application Load Balancer → nginx web servers (public subnets)
→ Node.js app servers (private subnets) → RDS MySQL (private subnets)

## What I built
- VPC with 6 subnets across 2 Availability Zones
- Security groups that allow each tier to be reached only by the tier before it
- 2 web servers and 2 app servers on EC2
- Private, Single-AZ RDS MySQL database
- NAT Gateway for outbound internet access from private subnets
- Application Load Balancer with health checks

## Testing
The app stayed available after I stopped one web server.

## Screenshots

### Network
![VPC](screenshots/01-vpc.png)
![Subnets](screenshots/02-subnets.png)
![Public route table](screenshots/03-public-route-table.png)
![Private route table](screenshots/04-private-route-table.png)

### Security groups
![ALB security group](screenshots/05-alb-sg.png)
![Web security group](screenshots/06-web-sg.png)
![App security group](screenshots/07-app-sg.png)
![DB security group](screenshots/08-db-sg.png)

### Database and servers
![RDS](screenshots/09-rds.png)
![EC2 instances](screenshots/10-ec2-instances.png)
![NAT Gateway](screenshots/11-nat-gateway.png)
![Target group](screenshots/12-target-group.png)
![Load balancer](screenshots/13-load-balancer.png)

### Testing
![App in browser](screenshots/14-app-in-browser.png)
![Database connection](screenshots/15-db-connection.png)
![Failover](screenshots/16a-failover.png)
![Failover targets](screenshots/16b-failover-targets.png)

## Possible improvements
HTTPS, Auto Scaling, Multi-AZ RDS, Secrets Manager and Terraform.