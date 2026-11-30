# AWS VPC, Public & Private Subnets, and Bastion Host

## Overview
Configured a custom VPC (`vpc-06619b263410ae8fa`) in `ap-southeast-2` with public and private subnets, `bastion-host` (`i-0b8b69abca00144b3`, Public IP: `3.24.134.230`, Private IP: `10.0.1.239`, Security Group: `bastion-sg`), and `private-app-instance` (`i-07bec6a31b12def2f`, Private IP: `10.0.2.225`, Security Group: `private-app-sg`).

## Connectivity Verification
Verified SSH port `22` access from `bastion-host` to `private-app-instance` (`10.0.2.225`):

```bash
timeout 3 bash -c 'cat < /dev/null > /dev/tcp/10.0.2.225/22' && echo "PORT 22 OPEN" || echo "PORT 22 CLOSED"
