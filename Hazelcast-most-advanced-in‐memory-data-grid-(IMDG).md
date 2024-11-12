#### Hazelcast

`<img src="https://hazelcast.com/wp-content/themes/hazelcast/assets/img/hazelcast-logo.svg" alt="Hazelcast" height="22px" width="169px">`

Hazelcast is an in-memory computing platform that provides distributed data structures and computing capabilities. It allows you to manage large-scale, high-performance data across multiple servers, which can be used for caching, distributed computing, and other in-memory solutions. **Hazelcast supports both `client-server models` and `single-machine` configurations, enabling flexible and scalable architecture designs.**

 1. **Client-Server Model**
In the client-server model, you have a Hazelcast cluster running on the server-side (with multiple nodes), and one or more clients can connect to the cluster for data access and computation.
     * **Scenario**: A web application that needs to access distributed cache for faster retrieval of frequently accessed data (e.g., user sessions, product catalogs, etc.).
     * **Usage**: The client sends requests for data or computation, and the server-side Hazelcast cluster processes these requests and returns the result. The client does not need to have all data in memory but relies on the server cluster for distributed storage.

 2. **Single-Machine Model**
In the single-machine model, all Hazelcast instances run on a single node, and there's no need for clustering. This is often used for development, testing, or low-traffic environments where the overhead of clustering isn't necessary.
     * **Scenario**: A local application or microservice running on a single machine needs caching or distributed data structures but doesn't require multiple nodes.
     * **Usage**: Hazelcast runs on a single machine, and all data and operations are contained within that machine. This simplifies deployment but limits scalability.

```java
// Single node setup
Config config = new Config();
HazelcastInstance instance = Hazelcast.newHazelcastInstance(config);

// Access a distributed map
IMap<String, String> map = instance.getMap("myMap");
map.put("key", "value");
String value = map.get("key");
```

> In this case, all operations occur on a single Hazelcast instance running on one machine, and no clustering or partitioning occurs.

<details>
  <summary>HazelcastConfiguration to get HazelcastInstance <code><b>(Single-Machine Setup)</b></code></summary>

```xml
<dependency>
  <groupId>com.hazelcast</groupId>
  <artifactId>hazelcast</artifactId>
  <version>3.10.6</version>
</dependency>
```

```java
@Autowired
private HazelcastInstance hazelcastInstance;
```

```java
@Configuration
public class HazelcastConfiguration {
  static String imapName = "MLM_CACHE_MAP";
  /*
  Maximum number of seconds for each entry to stay in the map. Entries that are
  older than `time-to-live-seconds` and are not updated for `time-to-live-seconds` are automatically evicted from the map.
  Any integer between 0 and Integer.MAX_VALUE. 0 means infinite. Default is 0.
   */
  static int timeToLiveSeconds = 0;

  public Config hazelCastConfig() {
    int maxSizeOfMap = 200; // 
    MaxSizeConfig maxSizeConfig = new MaxSizeConfig(maxSizeOfMap, com.hazelcast.config.MaxSizeConfig.MaxSizePolicy.FREE_HEAP_SIZE);
    
    MapConfig setTimeToLiveSeconds = new MapConfig()
        .setName( imapName )
        .setMaxSizeConfig( maxSizeConfig )
        .setEvictionPolicy( com.hazelcast.config.EvictionPolicy.LRU )
        .setTimeToLiveSeconds( timeToLiveSeconds );
    
    Config config = new Config()
        .setInstanceName("HAZELCAST_INSTANCE")
        .addMapConfig( setTimeToLiveSeconds );
    config.setProperty("hazelcast.jmx", "true");
    config.setProperty("hazelcast.jmx.detailed", "true");
    
    NetworkConfig network = config.getNetworkConfig();
    JoinConfig join = network.getJoin();
    join.getMulticastConfig().setEnabled(false);
    return config;
  }

  @Bean
  public HazelcastInstance hazelcastInstance() {
    return Hazelcast.newHazelcastInstance(hazelCastConfig());
  }
}
```

</details>

-----

Key Use Cases of Hazelcast:

 * **Distributed Caching**: Store data across a cluster of machines for fast access and reduced database load.
 * **Distributed Data Structures**: Collections like maps, queues, sets, and lists that are distributed across multiple nodes.
 * **Event Processing**: Hazelcast can be used for stream processing and managing event-driven architectures.
 * **Distributed Computing**: Tasks can be parallelized and processed across a cluster.

#### [Hazelcast Configuration](https://docs.hazelcast.com/hazelcast/latest/configuration/understanding-configuration)

To configure a Hazelcast cluster or client, you can choose either static or dynamic configuration.

> NOTE: Hazelcast performs schema validation through the `hazelcast-config-<VERSION>.xsd` file, which comes with Hazelcast libraries.

**Hazelcast Instance**. Each instance is a `member and/or client` in a **`Hazelcast cluster`**. When you want to use Hazelcast's distributed data structures, you must first create an instance. Multiple Hazelcast instances can be created on a single JVM.

 * [**`Hazelcast.newHazelcastInstance(Config config)`**](https://docs.hazelcast.org/docs/4.0/javadoc/com/hazelcast/core/Hazelcast.html#newHazelcastInstance-com.hazelcast.config.Config-) - Creates a new HazelcastInstance (a new node in a cluster). This method allows you to create and run multiple instances of Hazelcast cluster members on the same JVM.

 * [**`Hazelcast.newHazelcastInstance()`**](https://docs.hazelcast.org/docs/4.0/javadoc/com/hazelcast/core/Hazelcast.html#newHazelcastInstance--) - Creates a new HazelcastInstance (a new node in a cluster). Based on the config file `-Dhazelcast.config=classpath:the-hazelcast-config.xml` which available in the Hazelcast librarie. EX: [_`v3.10/hazelcast-config-3.10.xsd`_](https://raw.githubusercontent.com/hazelcast/hazelcast/v3.10/hazelcast/src/main/resources/hazelcast-config-3.10.xsd), [_`v3.10.4/hazelcast-config-3.10.xsd`_](https://raw.githubusercontent.com/hazelcast/hazelcast/v3.10.4/hazelcast/src/main/resources/hazelcast-config-3.10.xsd)

----

 