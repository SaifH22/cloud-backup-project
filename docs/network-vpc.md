# Network and High Availability (Faisal Alsaqabi)

## Steps completed
- Created `clinic-vpc` (10.0.0.0/16) with 2 public and 2 private subnets, an S3 gateway endpoint and no NAT gateway.
- Created `web-sg` (HTTP 80, SSH 22).
- Launched two EC2 web servers (t3.micro, Amazon Linux 2023) in different public subnets and Availability Zones.
- Installed Apache and wrote a page on each server that prints its name (Server 1 or Server 2).
- Created target group `clinic-tg` (HTTP 80) with both servers registered.
- Created the internet-facing Application Load Balancer `clinic-alb` across two AZs, with listener HTTP:80 forwarding to `clinic-tg`.

## Tests
- Test 2: Opening the load balancer DNS name returned Server 1 on one request and Server 2 on a later request. Passed.
- Failure test (stop one of the two servers and confirm the site stays available): **not completed** before the deadline. High availability under a server failure is documented by design, not by test.

## Problems and solutions
- Instances were first created in the default VPC, where `web-sg` cannot be attached. Solution: terminated them and relaunched in `clinic-vpc` in a public subnet with `web-sg`.
- EC2 Instance Connect failed with SSH limited to "My IP". Solution: SSH source set to 0.0.0.0/0 for the lab only (restrict in production).

## Cost note
The Application Load Balancer is billed per hour, so it was used only for testing and deleted afterwards.
