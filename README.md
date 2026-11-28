# AWS S3 with Terraform

## Project overview

As part of my AWS cloud learning journey, I completed a guided Nextwork project where I used Terraform to provision an S3 bucket instead of creating it manually in the AWS console. I wanted to build on my understanding of Infrastructure as Code and get more familiar with AWS.

## Technologies used

- Terraform
- Amazon S3
- AWS IAM
- AWS CLI

## What I built

- An S3 bucket in the London region (`eu-west-2`).
- An S3 public access block with all four restrictions enabled.
- Environment, project and owner tags to organise the resource.
- An S3 object uploaded from a local image using Terraform.

## Deployment

The project uses a single `main.tf` file. To reproduce it, install Terraform and the AWS CLI, authenticate to an AWS account with appropriate S3 permissions, replace the example bucket name with a globally unique name, and place a non-sensitive file named `image.png` in the project directory. Do not put AWS credentials in the Terraform configuration.

```bash
aws sts get-caller-identity
terraform init
terraform plan
terraform apply
```

Review the plan before approving the deployment. The bucket name in this repository is a placeholder to avoid publishing my original identifier.

## Troubleshooting

When I initially ran `terraform plan`, Terraform returned a `no valid credential sources found` error. This was because Terraform was not authenticated with AWS. I installed and configured the AWS CLI with IAM credentials, which allowed Terraform to authenticate and provision the S3 bucket.

## Verification

I verified that the bucket was created in the AWS console. After adding the S3 object resource and applying the configuration again, I downloaded the uploaded image and compared it with the original local file to confirm the upload was successful.

## Cleanup

To remove the infrastructure created by the project, review the destruction plan and run:

```bash
terraform destroy
```

Check that the bucket and object are removed to avoid unnecessary AWS charges. If the lab used a dedicated IAM access key that is no longer needed, deactivate or delete it.

## Key learnings

This project helped me understand the Terraform workflow, the role of providers and resource blocks, AWS authentication and how to use the Terraform Registry to find additional resource configuration options. I also learnt how tags can be used to organise cloud resources.

## Project documentation

[View my Nextwork project documentation (PDF)](docs/project-documentation.pdf)

## Acknowledgements

This project was completed as part of [Nextwork](https://nextwork.ai/)'s guided AWS learning projects. This repository documents my original learning project rather than a production-ready infrastructure implementation.
