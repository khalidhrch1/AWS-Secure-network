# Secure Two-Tier AWS Network

A small AWS network that I built by hand in the AWS Console to practise subnetting, routing and traffic filtering. Region: eu-north-1 (Stockholm).

## Architecture

```mermaid
flowchart LR
  Internet --> IGW[Internet Gateway]
  subgraph VPC["lab-vpc 10.0.0.0/16"]
    IGW --> Web["public-subnet 10.0.1.0/24<br>web-server (nginx)"]
    Web -->|SSH and ping only| Priv["private-subnet 10.0.2.0/24<br>private-server"]
  end
```

## What I built
- A VPC with a public and a private subnet
- An internet gateway, and a route table (`0.0.0.0/0`) for the public subnet only
- `web-sg`: HTTP from anywhere, SSH from my IP only
- `private-sg`: SSH and ICMP from the web server's security group only
- Two Amazon Linux 2023 `t3.micro` servers

## Tests

| Test | Result |
|---|---|
| Open the web page from my browser | Success |
| Ping from web server to private server (10.0.2.153) | 0% packet loss |
| Ping 8.8.8.8 from web server | 0% packet loss (public subnet has internet) |
| SSH from web server to private server (agent forwarding) | Success |
| Ping 8.8.8.8 from private server | 100% packet loss, as expected (no internet route) |

## Screenshots
### 1. Web server
The nginx page opens from my browser, so the public subnet is reachable from the internet.

![Web page](screenshots/web.png)
### 2. Communication between subnets
The web server pings the private server (10.0.2.153) with 0% packet loss.

![Ping to private server](screenshots/ping-private.png)
### 3. Private server isolation
A ping from the private server to 8.8.8.8 fails (100% packet loss) because its subnet has no internet route.

![Private server has no internet](screenshots/no-internet.png)
### 4. Public route table
The 0.0.0.0/0 route points to the internet gateway, and 10.0.0.0/16 stays local.

![Public route table](screenshots/routes.png)

## Troubleshooting log
**Problem:** SSH to the web server failed with `Operation timed out`.

**Cause and fix:** The SSH rule in `web-sg` did not allow my current public IP. I updated the rule's source to **My IP**, and SSH connected.

## What I learned
- A subnet is public because its route table points to an internet gateway.
- Security groups are stateful.
- AWS reserves 5 IP addresses in every subnet.
