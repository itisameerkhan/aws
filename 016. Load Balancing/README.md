![demo](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Foe53c2oj2si8055d423q.png)

## ⭐ What is AWS Load Balancer?

AWS Elastic Load Balancing (ELB) distributes incoming application traffic automatically across multiple targets such as containers, EC2 instances, and IP addresses in one or more availability zones. This distributes and balances how frontend traffic reaches backend servers and increases the fault tolerance and availability of user applications. AWS load balancing also monitors registered targets for health and distributes traffic accordingly.

### ⚡ AWS Load Balancer Types
There are four AWS load balancer types supported:

- AWS Classic Load Balancer [outdated]

- AWS Network Load Balancer (NLB)
- AWS Application Load Balancer (ALB)
- AWS Gateway Load Balancer (GLB)


> [!NOTE]
> The previous-generation AWS classic type of load balancer is now only recommended where users have instances running on an EC2-Classic network. For all other users, AWS Classic Load Balancer features can be replaced by either AWS Network Load Balancer (NLB) or AWS Application Load Balancer (ALB).

| Feature                              | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Classic Load Balancer (CLB) |
| ------------------------------------ | ------------------------------- | --------------------------- | --------------------------- |
| Protocols                            | HTTP, HTTPS                     | TCP                         | TCP, SSL, HTTP, HTTPS       |
| Platforms                            | VPC                             | VPC                         | EC2-Classic, VPC            |
| Health checks                        | ✅                               | ✅                           | ✅                           |
| CloudWatch metrics                   | ✅                               | ✅                           | ✅                           |
| Logging                              | ✅                               | ✅                           | ✅                           |
| Zonal fail-over                      | ✅                               | ✅                           | ✅                           |
| Connection draining                  | ✅                               | ✅                           | ✅                           |
| Multiple ports on same instance      | ✅                               | ✅                           | ✅                           |
| WebSockets                           | ✅                               | ✅                           | ❌                           |
| IP addresses as targets              | ✅                               | ✅                           | ❌                           |
| Load balancer deletion protection    | ✅                               | ✅                           | ❌                           |
| Path-based routing                   | ✅                               | ❌                           | ❌                           |
| Host-based routing                   | ✅                               | ❌                           | ❌                           |
| Native HTTP/2                        | ✅                               | ❌                           | ❌                           |
| Configurable idle connection timeout | ✅                               | ❌                           | ✅                           |
| Cross-zone load balancing            | ✅                               | ✅                           | ✅                           |
| SSL offloading                       | ✅                               | ❌                           | ✅                           |
| Server Name Indication (SNI)         | ✅                               | ❌                           | ❌                           |
| Sticky sessions                      | ✅                               | ❌                           | ✅                           |
| Back-end server encryption           | ✅                               | ❌                           | ✅                           |
| Static IP                            | ❌                               | ✅                           | ❌                           |
| Elastic IP address                   | ❌                               | ✅                           | ❌                           |
| Preserve source IP address           | ❌                               | ✅                           | ❌                           |
| Resource-based IAM permissions       | ✅                               | ✅                           | ✅                           |
| Tag-based IAM permissions            | ✅                               | ✅                           | ❌                           |
| Slow start                           | ✅                               | ❌                           | ❌                           |
| User authentication                  | ✅                               | ❌                           | ❌                           |
