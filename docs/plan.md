Project Plan: Secure Cloud Infrastructure with Backup
## Progress - Nov 29
- Created a VPC (clinic-vpc) with 2 public and 2 private subnets and an S3 Gateway endpoint, with no NAT gateway to keep costs at zero.
- Created two Security Groups: web-sg (allows HTTP and SSH) and db-sg (allows MySQL only from web-sg).
