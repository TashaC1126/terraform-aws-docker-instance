Tasha's docker-instance Terraform Module



provider "aws" {
  region = "us-east-1"
}

module "docker_instance" {
    source = "<TashaC1126>/docker-instance/aws"
    key_name = "clarusway"
}