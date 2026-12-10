# Docker Networking: Interview Notes

## 1. What is Docker networking?

It lets containers talk to **each other**, to the **host machine**, and to the **outside world**.

Each container normally gets its own **network namespace**: its own IP address, network interfaces, routing table and ports.

## 2. How it works (on Linux)

| Part | Simple meaning |
|---|---|
| Network namespace | A private network space for each container |
| veth pair | A virtual cable: one end in the container, the other on the host |
| Bridge (`docker0`) | A virtual switch that connects containers |
| iptables / NAT | Rules that handle port mapping and internet access |
| Embedded DNS (`127.0.0.11`) | Finds containers by name on user-defined networks |

```
Container A (eth0)      Container B (eth0)
        |  veth                 |  veth
        +-------- bridge -------+
                    |
              NAT (iptables)
                    |
           Host network card ---> Internet
```

## 3. Network drivers (most asked topic)

| Driver | What it does | When to use |
|---|---|---|
| **bridge** (default) | Private network on one host | Most single-host apps |
| **host** | Container shares the host's network | High network performance |
| **none** | No external networking, only loopback | Isolated or secure jobs |
| **overlay** | Connects containers across many hosts | Docker Swarm |
| **macvlan** | Container gets its own MAC address and appears as a real device on the LAN | Legacy apps, network monitoring |
| **ipvlan** | Like macvlan, but containers share the host's MAC address | Networks that limit MAC addresses |

## 3A. The 5 main network types in detail

### 1. Bridge network

- **Meaning:** a private virtual network inside one host. It is the default.
- **How it works:** each container gets a private IP and connects to a virtual switch (bridge). NAT is used to reach the internet.
- **Outside access:** needs `-p`.
- **Good:** isolated, easy to use. **Limit:** single host only.
- **Example use:** web app and database on one server.

```bash
docker network create -d bridge app-net
docker run -d --name web --network app-net -p 8080:80 nginx
```

### 2. Host network

- **Meaning:** the container uses the host's network directly. No separate IP.
- **How it works:** no network namespace isolation, no bridge, no NAT.
- **Outside access:** the app's port is open on the host itself. `-p` is ignored.
- **Good:** fast. **Limit:** port conflicts, less secure.
- **Note:** made for Linux. Docker Desktop (4.34+) supports it only after enabling it in settings, with some limits.
- **Example use:** monitoring agents, apps using many ports.

```bash
docker run -d --network host nginx   # open http://localhost:80
```

### 3. None network

- **Meaning:** networking is switched off. Only the loopback (`lo`) interface exists.
- **Good:** maximum network isolation. **Limit:** cannot talk to anything over the network.
- **Example use:** offline batch jobs, processing sensitive files.

```bash
docker run --rm --network none alpine ip a
```

### 4. Overlay network

- **Meaning:** one virtual network spread across **many hosts**.
- **How it works:** uses VXLAN tunnels. Used with Docker Swarm.
- **Good:** containers on different servers talk by name. **Limit:** more setup and some overhead.
- **Encryption:** control traffic is encrypted by default. App data needs `--opt encrypted`.
- `--attachable` lets normal `docker run` containers join it.

```bash
docker swarm init
docker network create -d overlay --attachable my-overlay
docker service create --name web --network my-overlay --replicas 3 nginx
```

### 5. Macvlan network

- **Meaning:** the container looks like a **separate physical device** on your LAN, with its own MAC and IP.
- **How it works:** connects through the host's network card (`parent`), without a bridge or NAT.
- **Good:** direct LAN access, no port mapping. **Limits:** the host cannot talk to its own macvlan containers by default, the network card may need promiscuous mode, and most cloud providers block it.
- **Example use:** legacy apps, network monitoring tools.

```bash
docker network create -d macvlan \
  --subnet=192.168.1.0/24 --gateway=192.168.1.1 \
  -o parent=eth0 my-macvlan
docker run -d --network my-macvlan --ip 192.168.1.50 nginx
```

### Extra: IPvlan

- Containers get their own IP but **share the host's MAC address**.
- **L2 mode** (default) works like a switch. **L3 mode** routes between subnets, so the outside network needs routes to them.

```bash
docker network create -d ipvlan \
  --subnet=192.168.1.0/24 --gateway=192.168.1.1 \
  -o parent=eth0 -o ipvlan_mode=l2 my-ipvlan
```

## 4. Default bridge vs user-defined bridge

| Feature | Default `bridge` | User-defined bridge |
|---|---|---|
| Talk by container name | No (only by IP, or old `--link`) | **Yes**, built-in DNS |
| Isolation | All containers without `--network` join it | Only containers you add |
| Connect or disconnect while running | To leave it, you must recreate the container | Yes |
| Recommended | No | **Yes** |

```bash
docker network create mynet
docker run -d --name db --network mynet -e POSTGRES_PASSWORD=secret postgres
docker run -d --name web --network mynet nginx
# "web" can now reach the database at db:5432
```

## 5. Port mapping

Containers on a bridge network are private. To reach one from outside, **publish** a port.

```bash
docker run -d -p 8080:80 nginx              # hostPort:containerPort
docker run -d -p 127.0.0.1:8080:80 nginx    # only from this machine
docker run -d -P nginx                      # random host ports for all EXPOSEd ports
docker port <container>                     # show mappings
```

- `EXPOSE` in a Dockerfile is only **documentation**. It does not publish the port.
- `-p 8080:80` listens on **all host interfaces** by default.
- Containers on the same network do **not** need `-p` to talk to each other.

## 6. Useful commands

```bash
docker network ls                          # list networks
docker network create --driver bridge net1 # create
docker network inspect net1                # details, IPs, containers
docker network connect net1 web            # attach a container
docker network disconnect net1 web         # detach
docker network rm net1                     # delete
docker network prune                       # delete unused networks
```

## 7. Networking in Docker Compose

- Compose creates **one default network** per project.
- Services reach each other by **service name**.

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    networks: [frontend, backend]
  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: secret
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true   # no external access through this network
```

## 7A. More concepts interviewers ask

### CNM (Container Network Model)

Docker's networking design, implemented by the **libnetwork** library.

| Part | Meaning |
|---|---|
| Sandbox | The container's network setup (interfaces, routes, DNS) |
| Endpoint | The connection point between a sandbox and a network |
| Network | A group of endpoints that can talk to each other |

Kubernetes uses a different standard called **CNI**.

### IPAM, subnets and static IP

IPAM (IP Address Management) gives IPs to containers.

```bash
docker network create --subnet 172.20.0.0/16 --gateway 172.20.0.1 net2
docker run -d --network net2 --ip 172.20.0.10 nginx
```

### DNS and network aliases

Many containers can share one alias. DNS then returns their IPs, which gives basic load spreading (not a full load balancer).

```bash
docker run -d --network app-net --network-alias api nginx
docker run -d --network app-net --network-alias api nginx
docker run --dns 8.8.8.8 alpine cat /etc/resolv.conf   # custom DNS server
```

### Swarm service discovery and load balancing

- **VIP mode** (default): the service name points to one virtual IP that balances across replicas.
- **DNSRR mode** (`--endpoint-mode dnsrr`): DNS returns the replica IPs.
- **Ingress routing mesh:** a published service port works on **every node**, even a node with no replica.
- **docker_gwbridge:** a bridge that connects Swarm containers to the outside world.

### Container network mode

Share another container's network.

```bash
docker run -d --name app nginx
docker run --rm --network container:app alpine wget -qO- localhost
```

### Security options

- `--internal`: network with no external access.
- `-o com.docker.network.bridge.enable_icc=false`: blocks container-to-container traffic on that bridge.
- Put frontend and database on separate networks.
- Publish only the ports you need.

### Other points

- **IPv6:** create a network with `docker network create --ipv6 net6`.
- **Network plugins:** third-party drivers can be added to Docker.
- **MTU mismatch:** can make large transfers hang, often over VPNs or overlays.

## 8. Interview questions and answers

### Basic

**Q1. What are the Docker network drivers?**
bridge, host, none, overlay, macvlan and ipvlan.

**Q2. What is the default network?**
`bridge`. On Linux it uses the `docker0` interface.

**Q3. Difference between `EXPOSE` and `-p`?**
`EXPOSE` only documents the port. `-p` actually publishes it on the host.

**Q4. What does `-p 3000:80` mean?**
Traffic to port 3000 on the host goes to port 80 in the container.

**Q5. How do two containers talk to each other?**
Put them on the same user-defined network and use the container name.

### Intermediate

**Q6. Why is a user-defined bridge better than the default one?**
It gives DNS by name, better isolation, and live connect and disconnect.

**Q7. Bridge vs host network?**
Bridge gives the container its own IP and needs port mapping. Host shares the host's network, so there is less overhead and no mapping, but less isolation and possible port conflicts.

**Q8. Can two containers use port 80?**
Yes inside their own namespaces. But they cannot both publish to the same host IP and port. Use `-p 8081:80` and `-p 8082:80`. In host mode they would conflict.

**Q9. How does a container reach a service running on the host?**
Use `host.docker.internal` on Docker Desktop. On Linux, add `--add-host=host.docker.internal:host-gateway`. The host service must also listen on an address the container can reach, not only `127.0.0.1`.

**Q10. Can a container be on more than one network?**
Yes. Use `docker network connect`. This is common for a backend that talks to both frontend and database.

**Q11. Why does `localhost` not reach another container?**
`localhost` means the container itself. Use the other container's name.

### Advanced

**Q12. What is an overlay network?**
A virtual network across multiple Docker hosts. It uses **VXLAN** to wrap traffic and send it between hosts.

**Q13. Which ports does Swarm need between hosts?**
2377/TCP (cluster management), 7946/TCP and UDP (node communication), 4789/UDP (overlay traffic).

**Q14. How does a container access the internet?**
Traffic goes through the veth pair to the bridge, then the host applies **NAT (masquerade)** so it leaves with the host's IP.

**Q15. What is `--network container:<name>`?**
The new container shares another container's network, so they can talk over `localhost`. Kubernetes Pods use a similar idea.

**Q16. Is a published port protected by `ufw`?**
Not necessarily. Docker's firewall rules can bypass `ufw`. Bind to `127.0.0.1` or add rules in the `DOCKER-USER` chain (iptables).

**Q17. What is CNM?**
Docker's network model with three parts: sandbox, endpoint and network.

**Q18. What is the ingress routing mesh?**
In Swarm, any node accepts traffic on a published port and forwards it to a running replica.

**Q19. Why can't the host ping its macvlan container?**
Linux blocks direct traffic between a parent interface and its macvlan children. A macvlan interface on the host is a common fix.

**Q20. How do you give a container a fixed IP?**
Create a user-defined network with a subnet, then use `--ip`.

## 9. Scenario question: "My app cannot connect to the database"

Check in this order:

1. Are both containers running? `docker ps`
2. Any errors? `docker logs <container>`
3. Are they on the same network? `docker network inspect <network>`
4. Is the app using the **container or service name**, not `localhost`?
5. Is it using the **container port**, not the host port?
6. Is the database ready and listening on `0.0.0.0`?
7. Does the name resolve? `docker exec <app> getent hosts db`

## 10. Quick revision

- **bridge** = single host, default
- **host** = share host network
- **none** = no network
- **overlay** = multi-host
- **macvlan** = looks like a physical device
- Name-based DNS works on **user-defined** networks
- `-p host:container` publishes, `EXPOSE` only documents
