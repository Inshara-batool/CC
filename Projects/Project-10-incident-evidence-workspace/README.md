# Project 10 — Cloud Incident Evidence Collection and Response Workspace

## Overview
A defensive cloud incident response lab built with Terraform, Ansible, and Bash.

The workspace provisions two Linux application servers and one evidence
collector/portal server in an isolated AWS environment.

## Objectives
- Provision infrastructure using Terraform.
- Configure Linux and Nginx using Ansible.
- Collect read-only incident evidence.
- Generate SHA-256 integrity manifests.
- Preserve evidence before and after remediation.
- Present sanitized incident summaries through a restricted portal.
- Verify recovery and clean up AWS resources.

## Architecture
- APP-01: Application server.
- APP-02: Application server.
- COLLECTOR-01: Evidence collection and reporting server.

## Technology
- AWS EC2 and VPC
- Terraform
- Ansible
- Bash
- Linux
- Nginx
- SHA-256

## Security
No credentials, private keys, Terraform state, or raw evidence bundles
should be committed to this repository.

## Project status
Initial repository foundation established. Infrastructure and automation
will be implemented in subsequent development stages.
