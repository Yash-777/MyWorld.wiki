#### Hazelcast In-Memory Data Grid [IMDG Doc](https://docs.hazelcast.com/imdg/4.2/clients/java)

> Hazelcast Clusters

> [Discovering Members by Multicast](https://docs.hazelcast.org/docs/3.5.5/manual/html-single/index.html#discovering-members-by-multicast)

With the multicast auto-discovery mechanism, Hazelcast allows cluster members to find each other using multicast communication. The cluster members do not need to know the concrete addresses of the other members, they just multicast to all the other members for listening. It depends on your environment if multicast is possible or allowed.

[Hazelcast Tutorial](https://hazelcast.com/resources/hazelcast-tutorial-hello-world-example-java/) [Youtube](https://www.youtube.com/watch?v=BkF1cUHpBf0&t=336s&ab_channel=Saggu) we set up a basic Hazelcast cluster. We will create multiple Hazelcast nodes. We will create Eclipse maven project.