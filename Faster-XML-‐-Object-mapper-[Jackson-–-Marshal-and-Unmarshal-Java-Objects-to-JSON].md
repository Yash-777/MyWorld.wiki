#### Faster XML - Object mapper

FasterXmlObjectMappperJSON `objectMapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);`
<details>
  <summary><b>FasterXmlObjectMappperJSON.java</b> Example to read and write from file</summary>

```java
public class FasterXmlObjectMappperJSON {
    
    static String payLoadJsonFile = "D:/emp.json";
    public static void main(String[] args) throws StreamReadException, DatabindException, IOException {
        Employee e = Employee.builder()
                .id(777).age(30)
                .name("Yashwanth").first("Yash").last("M")
                //.address("HYD")
                .build();
        
        FasterXmlObjectMappperJSON obj = new FasterXmlObjectMappperJSON();
        obj.writeObj(e);
        
        Employee readJson = obj.readJson();
        System.out.println("readJson:"+readJson);
    }
    public File getFile(String payLoadJsonFile) {
        return new File(payLoadJsonFile);
        //new java.io.File(getClass().getClassLoader().getResource( payLoadJsonFile ).getFile());
    }
    public ObjectMapper getObjectMapper() {
        ObjectMapper objectMapper = new com.fasterxml.jackson.databind.ObjectMapper();
        objectMapper.configure(com.fasterxml.jackson.databind.DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        objectMapper.configure(com.fasterxml.jackson.databind.SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, true);
        objectMapper.setSerializationInclusion(com.fasterxml.jackson.annotation.JsonInclude.Include.NON_NULL);
        //objectMapper.writer(new DefaultPrettyPrinter());
        return objectMapper;
    }
    public Boolean writeObj(Employee result) throws StreamWriteException, DatabindException, IOException {
        File file = getFile(payLoadJsonFile);
        ObjectMapper objectMapper = getObjectMapper();
        objectMapper.writerWithDefaultPrettyPrinter().writeValue(file, result);
        try {
            String nodeName = "name";// Employee.name
            JsonNode readTree = objectMapper.readTree(file);
            if (readTree.get(nodeName) != null) { 
                System.out.println("Specific Node:"+readTree.get(nodeName).toString());
            }
            System.out.println("Full Tree:\n"+readTree.toPrettyString());
            return Boolean.TRUE;
        } catch (JsonProcessingException e) {
            return Boolean.FALSE;
        }
    }
    public Employee readJson() throws StreamReadException, DatabindException, IOException {
        File file = getFile(payLoadJsonFile);
        ObjectMapper mapper = getObjectMapper();
        return mapper.readValue(file, new com.fasterxml.jackson.core.type.TypeReference<Employee>(){});
    }
}
@Data @Builder @AllArgsConstructor @NoArgsConstructor
//@lombok.NoArgsConstructor(lombok.AccessLevel.PRIVATE)
class Employee {
    int id, age;
    String name, first, last, address;
}
```

</details>

<details><summary>@com.fasterxml.jackson.annotation.JsonPropertyOrder</summary>

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
@JsonPropertyOrder({
    "orderId",
    "subOrders",
    "orderDate"
})
@Data
@AllArgsConstructor
@NoArgsConstructor
public class Order implements Serializable {

    private static final long serialVersionUID = 1L;

    private String orderId;

    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "dd.MM.yyyy HH:mm:ss")
    private Timestamp orderDate;

    private List<SubOrderItem> subOrders;

    public List<SubOrderItem> getItemsByStatus(OrderStatus status) {
        return subOrders.stream()
                .filter(item -> item.getStatus() == status)
                .collect(Collectors.toList());
    }

    @Override
    public String toString() {
        try {
            ObjectMapper mapper = new ObjectMapper();
            return mapper.writerWithDefaultPrettyPrinter().writeValueAsString(this);
        } catch (JsonProcessingException e) {
            return "Error generating JSON: " + e.getMessage();
        }
    }

    // Nested classes
    @Data
    @AllArgsConstructor
    @NoArgsConstructor
    public static class SubOrderItem {
        private String uniqueId; // e.g. UUID.randomUUID().toString()
        private ProductDetails productDetails;
        private OrderStatus status;
    }

    @Data
    @AllArgsConstructor
    @NoArgsConstructor
    public static class ProductDetails {
        private String productId;
        private String model;
        private String category;
        private double price;
    }

    public enum OrderStatus {
        CONFIRMED,
        SHIPPED,
        OUT_FOR_DELIVERY,
        DELIVERED,
        RETURNED,
        CANCELED
    }

    // Sample usage
    public static void main(String[] args) {
        ProductDetails laptop = new ProductDetails("P001", "Dell XPS 15", "Laptop", 1200.0);
        ProductDetails laptop2 = new ProductDetails("P001", "Dell XPS 15", "Laptop", 1200.0);
        ProductDetails toaster = new ProductDetails("P002", "Philips Toaster", "Home Appliance", 49.99);

        Order order = new Order();
        order.setOrderId("ORD-2025-0001");
        order.setOrderDate(new Timestamp(System.currentTimeMillis()));
        order.setSubOrders(List.of(
                new SubOrderItem(UUID.randomUUID().toString(), laptop, OrderStatus.CONFIRMED),
                new SubOrderItem(UUID.randomUUID().toString(), laptop2, OrderStatus.OUT_FOR_DELIVERY),
                new SubOrderItem(UUID.randomUUID().toString(), laptop, OrderStatus.RETURNED),
                new SubOrderItem(UUID.randomUUID().toString(), toaster, OrderStatus.CANCELED)
        ));

        System.out.println("Full Order JSON:\n" + order);
        System.out.println("\nReturned Items:\n" + order.getItemsByStatus(OrderStatus.RETURNED));
    }
}
```

```java
@JsonInclude(JsonInclude.Include.NON_NULL)
@JsonPropertyOrder({
    "orderId",
    "orderDate",
    "items",
    "confirmedItems",
    "shippedItems",
    "outForDeliveryItems",
    "deliveredItems",
    "returnedItems",
    "canceledItems"
})
@Data
@AllArgsConstructor
@NoArgsConstructor
public class OrderReportJson implements Serializable {

    private static final long serialVersionUID = 1L;

    private String orderId;

    @JsonFormat(shape = JsonFormat.Shape.STRING, pattern = "dd.MM.yyyy HH:mm:ss")
    private Timestamp orderDate;

    // Key: Item name, Value: ProductDetails
    private Map<String, ProductDetails> items;

    private List<String> confirmedItems;
    private List<String> shippedItems;
    private List<String> outForDeliveryItems;
    private List<String> deliveredItems;
    private List<String> returnedItems;
    private List<String> canceledItems;

    @Override
    public String toString() {
        try {
            ObjectMapper mapper = new ObjectMapper();
            return mapper.writerWithDefaultPrettyPrinter().writeValueAsString(this);
        } catch (JsonProcessingException e) {
            return "Error generating JSON: " + e.getMessage();
        }
    }

    // Nested static ProductDetails class
    @Data
    @AllArgsConstructor
    @NoArgsConstructor
    @JsonInclude(JsonInclude.Include.NON_EMPTY)
    public static class ProductDetails {
        private String productId;
        private String category;
        private int quantity;
        private double price;
    }

    public static void main(String[] args) {
        OrderReportJson.ProductDetails pd1 = new OrderReportJson.ProductDetails("P001", "Electronics", 2, 299.99);
        OrderReportJson.ProductDetails pd2 = new OrderReportJson.ProductDetails("P002", "Home Appliance", 1, 149.49);

        OrderReportJson order = new OrderReportJson();
        order.setOrderId("ORD123456");
        order.setOrderDate(new Timestamp(System.currentTimeMillis()));
        order.setItems(Map.of(
                "Laptop", pd1,
                "Toaster", pd2
        ));
        order.setConfirmedItems(List.of("Laptop", "Toaster"));
        order.setShippedItems(List.of("Laptop"));
        order.setOutForDeliveryItems(List.of("Laptop"));
        order.setDeliveredItems(List.of("Laptop"));
        order.setReturnedItems(List.of());
        order.setCanceledItems(List.of("Toaster"));

        System.out.println("Order JSON:\n" + order);
    }
}
```

</details>

#### Enum `JsonInclude.Include` used to Exclude property in JSON-Response

Enumeration used with [JsonInclude](https://www.javadoc.io/static/com.fasterxml.jackson.core/jackson-annotations/2.1.1/com/fasterxml/jackson/annotation/JsonInclude.html) to define which properties of Java Beans are to be included in serialization.

|  Constant |  Summary  |
| :--         | :-- |
| ALWAYS      | Value that indicates that property is to be always included, independent of value of the property. |
| NON_DEFAULT | Value that indicates that only properties that have values that differ from default settings (meaning values they have when Bean is constructed with its no-arguments constructor) are to be included. |
| NON_EMPTY   | Value that indicates that only properties that have values that values that are null or what is considered empty are not to be included. |
| NON_NULL    | Value that indicates that only properties with non-null values are to be included. |

##### 

Global feature that can be used to suppress all failures caused by unknown (unmapped) properties:

```java
// jackson 1.9 and before
objectMapper.configure(DeserializationConfig.Feature.FAIL_ON_UNKNOWN_PROPERTIES, false);
// or jackson 2.0
objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
```

<table ><tbody ><tr></tr><tr><td><details ><summary><sub><b>Click to see more:</b></sub><h6> `@EnableWebMvc @Configuration` class WebConfig </h6>

```java
@Bean
public ObjectMapper objectMapper() {
    final ObjectMapper objectMapper = new ObjectMapper();
    objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    objectMapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
    objectMapper.configure(SerializationFeature.FAIL_ON_EMPTY_BEANS, false);
    objectMapper.configure(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, true);
    return objectMapper;
}
```

</summary><hr>

```java
@EnableWebMvc @Configuration
@PropertySource(ignoreResourceNotFound = true, value = {"file:${CONFIG_HOME}/application.properties", "file:${CONFIG_HOME}/application_override.properties"})
public class WebConfig extends WebMvcConfigurerAdapter {
    private static final Logger LOGGER = LoggerFactory.getLogger(WebConfig.class);
    @Bean
    public static PropertySourcesPlaceholderConfigurer propertyPlaceHolderConfigurer() {
        return new PropertySourcesPlaceholderConfigurer();
    }

    @Override
    public void addCorsMappings(final CorsRegistry registry) {
        super.addCorsMappings(registry); // https://en.wikipedia.org/wiki/Cross-origin_resource_sharing

        registry.addMapping("/*/**").allowedMethods("PUT", "DELETE", "POST", "GET", "OPTIONS").allowedOrigins("*");
        registry.addMapping("/*").allowedMethods("PUT", "DELETE", "POST", "GET", "OPTIONS").allowedOrigins("*");
    }
    
    @Bean
    public ObjectMapper objectMapper() {
        final ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
        objectMapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
        objectMapper.configure(SerializationFeature.FAIL_ON_EMPTY_BEANS, false);
        objectMapper.configure(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, true);
        return objectMapper;
    }
    @Bean
    public MappingJackson2HttpMessageConverter jaksonMessageConverter() {
        final MappingJackson2HttpMessageConverter jaksonMessageConverter = new MappingJackson2HttpMessageConverter();
        jaksonMessageConverter.setObjectMapper(objectMapper());
        return jaksonMessageConverter;
    }
    
    @Bean
    public WebServerFactoryCustomizer<ConfigurableServletWebServerFactory> embeddedServletContainerCustomizer() {

        return new WebServerFactoryCustomizer<ConfigurableServletWebServerFactory>() {
            private static final String CONTEXT_PATH = "/api";

            @Override
            public void customize(final ConfigurableServletWebServerFactory factory) {
                int port = 8084;
                try {
                    final String portString = System.getProperty("server.port");
                    if (portString != null) {
                        port = Integer.parseInt(portString);
                    }
                    LOGGER.info("Server running on the port {} ", port);
                } catch (final NumberFormatException e) {
                    LOGGER.debug("Error while reading server.port ", e);
                }
                LOGGER.trace("Customizing embeddedServlet container  using port :{} and contextPath :{}", port, CONTEXT_PATH);
                factory.setPort(port);
            }
        };
    }
}
```

</details></td></tr></tbody>
</table>


##### Jackson JSON - @JsonInclude NON_DEFAULT

> To Exclude the **Primitive-Property**(`byte,int,Long,...`) in `org.springframework.http.ResponseEntity<? extends Object>`
 
```java
@com.fasterxml.jackson.annotation.JsonInclude(com.fasterxml.jackson.annotation.JsonInclude.Include.NON_DEFAULT)
private long version;

// OR

ObjectMapper.setDefaultPropertyInclusion(JsonInclude.Include.NON_DEFAULT);
```
