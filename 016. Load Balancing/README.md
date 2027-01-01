![demo](https://media2.dev.to/dynamic/image/width=800%2Cheight=%2Cfit=scale-down%2Cgravity=auto%2Cformat=auto/https%3A%2F%2Fdev-to-uploads.s3.amazonaws.com%2Fuploads%2Farticles%2Foe53c2oj2si8055d423q.png)

## ⭐ What is AWS Load Balancer?

AWS Elastic Load Balancing (ELB) distributes incoming application traffic automatically across multiple targets such as containers, EC2 instances, and IP addresses in one or more availability zones. This distributes and balances how frontend traffic reaches backend servers and increases the fault tolerance and availability of user applications. AWS load balancing also monitors registered targets for health and distributes traffic accordingly.

### ⚡ AWS Load Balancer Types
There are four AWS load balancer types supported:

- AWS Classic Load Balancer [outdated]

- AWS Network Load Balancer (NLB) (Layer 4 OSI)
- AWS Application Load Balancer (ALB) (layer 7 OSI)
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


## ⭐ Network Load Balancer 

A Network Load Balancer functions at the fourth layer of the Open Systems Interconnection (OSI) model. It can handle millions of requests per second.

| Layer | OSI Layer Name | Description                                                                             |
| ----- | -------------- | --------------------------------------------------------------------------------------- |
| 7     | Application    | Accesses protocols used by applications to communicate data to end users.               |
| 6     | Presentation   | Configures data into an acceptable format via translation, encryption, and compression. |
| 5     | Session        | Manages connections and the opening and closing of sessions between devices.            |
| 4     | Transport      | Handles data transmission between devices using UDP and TCP protocols.                  |
| 3     | Network        | Conducts routing between different networks, determining the most efficient path.       |
| 2     | Data Link      | Handles node-to-node data transfer between devices on the same network.                 |
| 1     | Physical       | Converts data into bits to carry it across physical network equipment.                  |

##  ⭐ Load Balancing Algorithms

A **load balancing algorithm** is a set of rules used by a load balancer to decide which server should receive an incoming request.

There are two main categories:

1. Static Load Balancing
2. Dynamic Load Balancing

## **1. Static Load Balancing**

Static algorithms distribute traffic using fixed rules. They do not consider the current server load.

| Algorithm                | Simple explanation                                                        | StayEasy example                                                                                                     |
| ------------------------ | ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Round Robin**          | Sends requests to servers one by one in order.                            | Request 1 → EC2 A1, Request 2 → EC2 A2, Request 3 → EC2 A1.                                                          |
| **Weighted Round Robin** | Gives more requests to servers with higher weights or capacity.           | A1 has weight 3 and A2 has weight 1, so A1 receives more requests.                                                   |
| **IP Hash**              | Uses the client's IP address to decide which server receives the request. | A user with the same IP will generally be mapped to the same server, depending on the hash and server configuration. |

## **2. Dynamic Load Balancing**

Dynamic algorithms check the current condition of servers before distributing traffic.

| Algorithm                      | Simple explanation                                                                     | StayEasy example                                                        |
| ------------------------------ | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| **Least Connections**          | Sends the request to the server with the fewest active connections.                    | A1 has 10 connections and A2 has 5, so the request goes to A2.          |
| **Weighted Least Connections** | Considers server capacity along with active connections.                               | A1 can handle more connections than A2, so it can receive more traffic. |
| **Least Response Time**        | Sends requests to the server that responds faster, considering active connections too. | A1 responds in 100 ms and A2 in 300 ms, so A1 may receive the request.  |
| **Resource-Based**             | Checks available server resources, such as CPU and memory, before sending requests.    | A1 CPU is 90% and A2 CPU is 30%, so A2 is preferred.                    |

### ⚡ CLASSIC LOAD BALANCER 

An older AWS load balancer that distributes incoming traffic across multiple EC2 instances. It operates at **OSI Layer 4 (Transport)** and **Layer 7 (Application)** and supports TCP, SSL, HTTP, and HTTPS protocols. It performs health checks, supports sticky sessions, and provides connection draining. It is suitable for basic load balancing but lacks modern features such as path-based and host-based routing.

---

## ⭐ APPLICATION LOAD BALANCER

**Application Load Balancer (ALB):** An AWS load balancer that operates at Layer 7 (Application Layer) and distributes incoming HTTP/HTTPS traffic across multiple targets, such as EC2 instances, based on routing rules like URL paths and hostnames.

Important features
- Traffic Distribution: Distributes incoming requests across multiple EC2 instances.

- Path-Based Routing: Routes requests to different target groups based on URL paths, such as /users and /bookings.
- Host-Based Routing: Routes requests based on domain names, such as users.stayeasy.com and booking.stayeasy.com.
- Health Checks: Checks whether backend instances are healthy and sends traffic to healthy targets.
- Sticky Sessions: Helps route requests from the same user to the same backend instance using cookies.
- SSL/TLS Termination: Can handle HTTPS encryption at the load balancer.
- Auto Scaling Integration: Works with Auto Scaling Groups to distribute traffic across dynamically changing EC2 instances.
- High Availability: Can distribute traffic across multiple Availability Zones.

---


### ⚡ Path Based Routing 

**Path-Based Routing:** An Application Load Balancer (ALB) feature that routes incoming requests to different target groups based on the URL path. It allows multiple backend services, such as User and Booking services, to run on separate EC2 instances behind a single load balancer.

### ⚡ Sticky Session

Sticky Session is a feature in AWS ALB that makes sure requests from the same user are sent to the same backend EC2 instance for a specified period of time.

Normally, a load balancer distributes incoming requests across multiple EC2 instances. Because of this, one request may go to EC2-1 and the next request may go to EC2-2.

Sticky Sessions help keep a user's requests connected to the same instance

#### EXAMPLE 

Imagine your StayEasy application has two EC2 instances running the Node.js backend.

- EC2-1: Handles user requests.

- EC2-2: Handles user requests.

#### Without Sticky Sessions:

1. User logs in, and ALB sends the request to EC2-1.

2. User requests their profile, and ALB sends it to EC2-2.
3. User makes another request, and ALB sends it to EC2-1.

#### With Sticky Sessions:

1. User logs in, and ALB sends the request to EC2-1.

2. ALB uses a cookie to remember the selected instance.
3. User requests their profile, and ALB sends it to EC2-1 again.
4. Subsequent requests also go to EC2-1 while the sticky session is valid and the instance is available.

### ⚡ TARGET GROUPS 

A Target Group is a collection of backend resources (targets), such as EC2 instances, where the Application Load Balancer (ALB) forwards incoming requests.

In simple words, ALB receives incoming requests, and the Target Group identifies which backend instances should receive those requests.

![demo](../ASSETS/demo55.png)


### APPLICATION LOAD BALANCER OVERVIEW 

With Application Load Balancers, the load balancer node that receives the request uses the following process:

- Evaluates the listener rules in priority order to determine which rule to apply.

- Selects a target from the target group for the rule action, using the routing algorithm configured for the target group. The default routing algorithm is round robin. Routing is performed independently for each target group, even when a target is registered with multiple target groups.


### ⚡ Benefits of using Application Load Balancer

Using an Application Load Balancer instead of a Classic Load Balancer has the following benefits:

- Advanced Routing: Route traffic based on URL paths, hostnames, HTTP headers, methods, query parameters, and source IPs.

- Multi-App Support: Route requests to multiple apps on a single EC2 instance or on various target groups.

- Flexible Target Options: Register EC2 instances, IP addresses (even those outside the VPC), and Lambda functions.

- Built-in Redirects & Custom Responses: Set up URL redirects in no time and return custom HTTP responses.
- User Authentication: Authenticate users through corporate or social identities prior to forwarding traffic.
- Container & ECS Support: Integrate with ECS effortlessly by automatically allocating ports and managing container tasks.
- Independent Health Checks: Scale and monitor individual services using target group-specific health checks and metrics.
- Better Logging & Performance: Get full, compressed logs and benefit from better overall load balancer efficiency.

---

## ⭐ APPLICATION LOAD BALANCER (hands on)

![demo](../ASSETS/demo64.png)

### ⚡ CREATE 2 EC2 INSTANCES

![de](../ASSETS/demo56.png)

### ⚡ CREATE TARGET GROUPS 

A **Target Group** is a collection of EC2 instances running the same application. The Application Load Balancer uses it to distribute incoming requests across those instances and send traffic only to healthy instances.

![demo](../ASSETS/demo57.png)

We select **Instances** because our application is running on EC2 instances, and we want the load balancer to distribute traffic across those EC2 servers.

![demo](../ASSETS/demo58.png)

#### **Protocol: HTTP**

We select **HTTP** because our Node.js application communicates with the load balancer using HTTP.

#### **Port: 8080**

We select **8080** because our Node.js backend application is listening on port 8080 and receives requests there.

#### **IP address type: IPv4**

We select **IPv4** because our EC2 instances use private IPv4 addresses for communication within the VPC.

![demo](../ASSETS/demo59.png)

#### **VPC**

We select the **same VPC** where our EC2 instances are running so the target group can communicate with those instances through the private network.

#### **Protocol version: HTTP1**

We select **HTTP1** because our Node.js Express application uses standard HTTP/1.1 communication.

**Why not HTTP2 or gRPC?**\
Our application doesn't require HTTP/2-specific or gRPC communication, so HTTP1 is sufficient.

![demo](../ASSETS/demo60.png)

#### **Health check protocol: HTTP**

We select **HTTP** because our Node.js application accepts HTTP requests, and the load balancer uses HTTP to check whether the EC2 instances are working.

#### **Health check path:&#x20;**`/`

We select `/` because our backend has a root endpoint that returns a successful response when the application is running.

**Purpose:** The ALB periodically sends requests to `/` on each EC2 instance. If an instance responds successfully, it is marked **Healthy**; otherwise, it can be marked **Unhealthy**.

![demo](../ASSETS/demo61.png)

#### **Register targets**

Here we select the EC2 instances that will receive traffic from the Application Load Balancer.

- **stayeasy-1:** First EC2 instance running our User application.
- **stayeasy-2:** Second EC2 instance running the same User application.

We select both instances because we want the ALB to distribute incoming requests across both servers.

**Port:&#x20;**`8080` — Both applications listen on port 8080.

###  ⚡LOAD BALANCERS


We use an **Application Load Balancer** to distribute incoming application traffic across multiple EC2 instances, preventing one server from handling all requests.

It also performs health checks and sends traffic only to healthy instances, improving **availability, reliability, and scalability**.

![demo](../ASSETS/demo62.png)

#### **Application Load Balancer – Basic Configuration**

**1. Load balancer name:** `stayeasy-loadbalancer`

A unique name used to identify the load balancer in AWS.

**2. Scheme: Internet-facing**

We select this because we want users to access our application over the internet using the ALB's public DNS.

**3. IP address type: IPv4**

We select IPv4 because our EC2 instances communicate using IPv4 addresses.

![demo](../ASSETS/demo63.png)

#### **Listeners and Routing**

**1. Protocol: HTTP**

We select HTTP because users will communicate with our Application Load Balancer using HTTP requests.

**2. Port: 80**

We select port 80 because it is the standard port for HTTP traffic coming from users' web browsers.

**3. Routing action: Forward to target groups**

We select this because we want the ALB to forward incoming requests to our registered EC2 instances through the target group.

**4. Target group:&#x20;**`stayeasy-targetgroup`

We select this target group because it contains our two EC2 instances running the same StayEasy User application.

**5. Weight: 1 (100%)**

We set the weight to 1 because this is the only target group receiving traffic. It receives 100% of the requests.

**6. Target group stickiness: Disabled**

We keep stickiness disabled because we want the ALB to distribute requests across both healthy EC2 instances instead of keeping a user's requests tied to one target group.

