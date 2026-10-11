## RIPv2


```text
The mechanism that RIPv2 uses so that routers in a network can build their
routing table is a Distance Vector. This allows the routers to hop using a hop
count metric that’s used to find the quickest (shortest) way to their destination.
This is known as the Bellman-Ford algorithm.
```

### Limitations

```text
The limitations of RIP on a larger network are that the maximum number of hops it can use from
source to destination is 15; otherwise, it won’t broadcast. The bandwidth usage would go to
waste since, when RIP broadcasts, it sends out the entire routing table. Also is slow to converge
when the routers have to verify the table information, especially when it’s updated.
```

● Max number of hops: 15 (from source to destination)


● High bandwidth usage from broadcasting (sends out the entire routing table every 30-60
seconds typically)


● Slow to converge (slow to verify routing table information)

<img width="887" height="447" alt="image" src="https://github.com/user-attachments/assets/37a70ade-fe9d-43d4-89ce-4654037b8a46" />


---


## OSPF

```text
The mechanism OSPF uses so that routers in a network can build their routing
table is by using Link State Advertistment (LSA) which sents out an hello
message (keep alive messages) to the router it’s adjacent to and from their it
keeps sending out packets to its neighbors (routers) to map out the rest of the
network. RIPv2 does not map but relies on hop counts from routers.
```

● Scalable method for IGP


● Routers figure out who their neighbors are


● Only need to send packets when there is an update


● Sends a “hello” message every 10 seconds

```text
OSPF uses the “Cost” Metric by mapping out the network and finding which route
costs less to get to its destination to conserve bandwidth through the network.
```
<img width="878" height="455" alt="image" src="https://github.com/user-attachments/assets/7d78e651-afbe-45e6-b9da-bfb52b5a7552" />

---

# Routing Protocols

```text
Routers use “routing protocols” to exchange routing information
with each other

o IGP is used to refer to the process running on routers inside an
organization’s network

o EGP is used to refer to the process running between routers bordering
directly connected ISP networks
```

### Interior Gateway Protocol

• Within an Organization

• Carries information about internal infrastructure prefixes

• Widely used IGPs:

o RIPv2

o OSPF

o ISIS

---


### Exterior Gateway Protocol

• Used to convey routing information between Organizations

• De-coupled from the IGP

• Current widely-use EGP is BGP (Border Gateway Protocol)