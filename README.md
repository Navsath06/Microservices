# AWS Microservices Architecture Using Application Load Balancer (ALB)

## Project Overview
This project demonstrates a microservices-based architecture using AWS Application Load Balancer (ALB). Two independent services, Mobile Store and Electronics Store, are deployed on separate EC2 instances. The Application Load Balancer distributes incoming HTTP requests to the appropriate service using path-based routing.

## Project Objectives
- Deploy multiple microservices on AWS EC2 instances.
- Configure an Application Load Balancer.
- Implement path-based routing.
- Create separate Target Groups for Mobile and Electronics services.
- Configure security groups for controlled communication.
- Test service accessibility through the ALB DNS name.

## AWS Services Used
- **Amazon EC2:** Hosts the Mobile and Electronics web applications.
- **Application Load Balancer (ALB):** Distributes incoming HTTP requests between services.
- **Target Groups:** Maintain separate registered targets for each microservice.
- **Security Groups:** Control inbound and outbound network traffic.
- **Amazon VPC:** Provides the network environment for the infrastructure.

## Architecture Workflow
1. A user sends an HTTP request to the ALB DNS name.
2. The ALB receives the incoming request.
3. Path-based listener rules identify the requested service.
4. Requests matching the Mobile path are forwarded to the Mobile Target Group.
5. Requests matching the Electronics path are forwarded to the Electronics Target Group.
6. The respective EC2 instance processes the request and returns the response.

## Implementation Steps
1. Create a VPC with public and private subnets.
2. Launch EC2 instances for the Mobile and Electronics services.
3. Install and configure the web server on each EC2 instance.
4. Deploy the Mobile Store and Electronics Store sample web pages.
5. Create separate Target Groups:
   - Mobile Target Group (`mob-tg`) – Port 80
   - Electronics Target Group – Port 8080
6. Create an Application Load Balancer.
7. Configure HTTP listener rules with path-based routing:
   - Priority 1 – Mobile service
   - Priority 2 – Electronics service
8. Configure security groups to allow traffic from the ALB to the respective EC2 instances on their application ports.
9. Verify target health and test both services using the ALB DNS name.

## Testing and Validation
- Access the ALB DNS name with the Mobile path.
- Verify that the Mobile Store page is displayed.
- Access the ALB DNS name with the Electronics path.
- Verify that the Electronics Store page is displayed.
- Check the health status of both Target Groups.

## Expected Outcome
Both microservices are accessible through a single Application Load Balancer DNS name. Based on the requested URL path, the ALB forwards traffic to the appropriate Target Group and EC2 instance.

## Conclusion
This project demonstrates how AWS Application Load Balancer supports microservices architecture through path-based routing. It enables multiple independent services to operate behind a single entry point, improving application organization, scalability, and traffic management.

## Key Learning Outcomes
- Understanding microservices architecture.
- Configuring AWS Application Load Balancer.
- Implementing path-based routing.
- Creating and managing Target Groups.
- Configuring EC2 security groups.
- Monitoring target health and testing application connectivity.

## Project Screenshots
### 1.Mobile Target group health status 
[Click to view](Screenshots/Mob%20TG.png) 
### 2.Electronics Target group health status 
[Click to view](Screenshots/elec%20TG.png)
### 3.Mobile webpage 
[Click to view](Screenshots/webpage1.png) 
### 4.Electronics webpage
[Click to view](Screenshots/webpage2.png)
### 5.Default webpage 
[Click to view](Screenshots/webpage3.png) 
