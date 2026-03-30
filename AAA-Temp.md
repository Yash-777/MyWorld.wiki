
```java
package com.royalenfield.finance.config;

import org.apache.http.impl.client.CloseableHttpClient;
import org.apache.http.impl.client.HttpClients;
import org.apache.http.ssl.SSLContextBuilder;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Profile;
import org.springframework.http.client.HttpComponentsClientHttpRequestFactory;
import org.springframework.web.client.RestTemplate;

import javax.net.ssl.*;
import java.io.*;
import java.nio.file.*;
import java.security.*;
import java.security.cert.*;
import java.util.*;

/**
 * IDFCSSLConfig — Dev profile only
 *
 * Automatically fetches SSL certificates from all configured domain URLs at
 * startup, builds a combined JKS truststore in memory, and exposes a single
 * RestTemplate bean that trusts all of them.
 *
 * ── Why this exists ──────────────────────────────────────────────────────────
 * ZScaler intercepts TLS and re-signs traffic with its own root CA.
 * The JVM's default cacerts doesn't know about ZScaler's CA, causing:
 *   PKIX path building failed: unable to find valid certification path
 * This class fixes it without touching the system JVM or exporting certs
 * manually from the browser.
 *
 * ── Flow per domain ──────────────────────────────────────────────────────────
 * 1. resolvePort()              → use 443 for public HTTPS; use custom port if
 *                                 domain is suffixed with ":port" e.g. "host:8443"
 * 2. fetchCertChain()           → trust-all TLS socket, reads full chain [leaf→root]
 * 3. exportAndSyncCertFiles()   → for each cert in chain:
 *                                   • no file on disk  → write .cer + add to keystore
 *                                   • file exists, same size → skip (cert unchanged)
 *                                   • file exists, different size → overwrite .cer,
 *                                     remove old alias from keystore, add new cert
 * 4. exportTrustStoreJks()      → persist combined-truststore.jks to exportedcerts/
 * 5. idfcRestTemplate()         → SSLContext from KeyStore → CloseableHttpClient
 *                                  → RestTemplate bean
 *
 * ── Cert file naming ─────────────────────────────────────────────────────────
 * Files are named after the domain URL so it is obvious which host each belongs to:
 *   exportedcerts/app.uat-opt.idfcfirstbank.com-cert-0.cer   ← leaf
 *   exportedcerts/app.uat-opt.idfcfirstbank.com-cert-1.cer   ← intermediate
 *   exportedcerts/app.uat-opt.idfcfirstbank.com-cert-2.cer   ← ZScaler root
 *   exportedcerts/api-uat2.royalenfield.com-cert-0.cer
 *   exportedcerts/combined-truststore.jks
 *
 * ── application-dev.properties ───────────────────────────────────────────────
 * # Plain domain → port 443 used automatically (public HTTPS)
 * # "host:port"  → custom port used (internal / non-public services)
 * idfc.ssl.domains=app.uat-opt.idfcfirstbank.com,api-uat2.royalenfield.com,internal.local:8443
 */
@Profile("dev")                         // Active only when spring.profiles.active=dev
@Configuration
public class IDFCSSLConfig {

    private static final Logger logger = LoggerFactory.getLogger(IDFCSSLConfig.class);

    /**
     * Hardcoded truststore password — dev only.
     * Replace with @Value("${idfc.ssl.truststore.password}") + env variable for production.
     */
    private static final String TRUSTSTORE_PASSWORD = "re@ZscalerDev2025";

    /**
     * Export folder: {project working directory}/exportedcerts/
     * When running from IDE this resolves to the project root.
     * When running as a JAR this resolves to the directory the JAR is launched from.
     */
    private static final String EXPORT_DIR = "exportedcerts";

    /** Default port for public HTTPS domains that carry no explicit :port suffix */
    private static final int DEFAULT_HTTPS_PORT = 443;

    /** Comma-separated domain entries from application-dev.properties */
    @Value("${idfc.ssl.domains}")
    private String sslDomains;

    // ── Bean ──────────────────────────────────────────────────────────────────

    /**
     * Single RestTemplate bean that trusts all configured domain certificates.
     * Inject with: @Autowired @Qualifier("idfcRestTemplate") RestTemplate restTemplate;
     */
    @Bean(name = "idfcRestTemplate")
    public RestTemplate idfcRestTemplate() throws Exception {
        List<String> domainEntries = parseDomains(sslDomains);
        logger.info("IDFCSSLConfig : [dev] processing {} domain(s): {}", domainEntries.size(), domainEntries);

        KeyStore combinedTrustStore = buildCombinedTrustStore(domainEntries);

        SSLContext sslContext = SSLContextBuilder.create()
                .loadTrustMaterial(combinedTrustStore, null)
                .build();

        CloseableHttpClient httpClient = HttpClients.custom()
                .setSSLContext(sslContext)
                .build();

        logger.info("IDFCSSLConfig : [dev] idfcRestTemplate ready. Certs → {}/",
                Paths.get(EXPORT_DIR).toAbsolutePath());
        return new RestTemplate(new HttpComponentsClientHttpRequestFactory(httpClient));
    }

    // ── Core ──────────────────────────────────────────────────────────────────

    /**
     * Iterates over all configured domain entries.
     * For each: resolves port, fetches live cert chain, syncs .cer files and
     * keystore aliases, then persists the final JKS to disk.
     *
     * @param domainEntries list of "host" or "host:port" strings
     * @return fully populated KeyStore ready for SSLContext
     */
    private KeyStore buildCombinedTrustStore(List<String> domainEntries) throws Exception {
        KeyStore keyStore = KeyStore.getInstance(KeyStore.getDefaultType()); // JKS
        keyStore.load(null, TRUSTSTORE_PASSWORD.toCharArray());               // init empty store
        Files.createDirectories(Paths.get(EXPORT_DIR));                       // ensure folder exists

        for (String entry : domainEntries) {
            String host = resolveHost(entry);
            int    port = resolvePort(entry);

            logger.info("IDFCSSLConfig : ── domain: {} | port: {}", host, port);
            List<X509Certificate> chain = fetchCertChain(host, port);

            if (chain.isEmpty()) {
                logger.warn("IDFCSSLConfig : no certs retrieved for {} — skipping", host);
                continue;
            }

            exportAndSyncCertFiles(keyStore, host, chain);
        }

        exportTrustStoreJks(keyStore);
        return keyStore;
    }

    // ── Step 1 — Port resolution ──────────────────────────────────────────────

    /**
     * Extracts the hostname from a "host" or "host:port" entry.
     *
     * "app.uat-opt.idfcfirstbank.com"   → "app.uat-opt.idfcfirstbank.com"
     * "internal-service.local:8443"     → "internal-service.local"
     */
    private String resolveHost(String entry) {
        return entry.contains(":") ? entry.split(":")[0].trim() : entry.trim();
    }

    /**
     * Resolves the TLS port for a domain entry.
     *
     * Rules:
     *   • No colon in entry → public domain → use DEFAULT_HTTPS_PORT (443)
     *   • Has "host:port"   → internal/non-public domain → use that port
     *
     * Examples:
     *   "app.uat-opt.idfcfirstbank.com"  → 443   (public, no suffix)
     *   "api-uat2.royalenfield.com"       → 443   (public, no suffix)
     *   "internal-service.local:8443"    → 8443  (custom port provided)
     *
     * @param entry raw domain string from idfc.ssl.domains
     * @return resolved port number
     */
    private int resolvePort(String entry) {
        if (entry.contains(":")) {
            try {
                int port = Integer.parseInt(entry.split(":")[1].trim());
                logger.debug("IDFCSSLConfig : resolvePort → custom port {} for '{}'", port, entry);
                return port;
            } catch (NumberFormatException e) {
                logger.warn("IDFCSSLConfig : invalid port in '{}' — falling back to {}", entry, DEFAULT_HTTPS_PORT);
            }
        }
        logger.debug("IDFCSSLConfig : resolvePort → default port {} for '{}'", DEFAULT_HTTPS_PORT, entry);
        return DEFAULT_HTTPS_PORT;
    }

    // ── Step 2 — Fetch live cert chain from server ────────────────────────────

    /**
     * Opens a trust-all TLS handshake with host:port ONLY to read the server's
     * certificate chain. This trust-all context is never reused for real API calls.
     *
     * @param host resolved hostname
     * @param port resolved port
     * @return ordered list [leaf cert, intermediate(s), root CA]
     */
    private List<X509Certificate> fetchCertChain(String host, int port) {
        List<X509Certificate> chain = new ArrayList<>();
        try {
            SSLContext trustAllCtx = SSLContext.getInstance("TLS");
            trustAllCtx.init(null, new TrustManager[]{new X509TrustManager() {
                private X509Certificate[] captured;

                @Override public void checkClientTrusted(X509Certificate[] c, String a) {}

                @Override
                public void checkServerTrusted(X509Certificate[] c, String a) {
                    this.captured = c;                      // capture what the server sends
                }

                @Override
                public X509Certificate[] getAcceptedIssuers() {
                    return captured != null ? captured : new X509Certificate[0];
                }
            }}, new SecureRandom());

            try (SSLSocket socket = (SSLSocket) trustAllCtx.getSocketFactory()
                    .createSocket(host, port)) {
                socket.setSoTimeout(10_000);
                socket.startHandshake();

                for (Certificate cert : socket.getSession().getPeerCertificates()) {
                    if (cert instanceof X509Certificate) {
                        chain.add((X509Certificate) cert);
                    }
                }
            }
            logger.info("IDFCSSLConfig : fetched {} cert(s) from {}:{}", chain.size(), host, port);
        } catch (Exception e) {
            logger.error("IDFCSSLConfig : failed to fetch cert chain from {}:{} — {}", host, port, e.getMessage());
        }
        return chain;
    }

    // ── Step 3 — Export .cer files + sync keystore ────────────────────────────

    /**
     * For each certificate in the chain, decides whether to add, replace, or skip
     * — both the .cer file on disk and the alias in the keystore.
     *
     * Decision table (evaluated per cert index i):
     *
     *   ┌──────────────────────────────────────┬────────────────────────────────────────────────┐
     *   │ .cer file state                      │ Action                                         │
     *   ├──────────────────────────────────────┼────────────────────────────────────────────────┤
     *   │ Does not exist                       │ Write .cer  +  add alias to keystore  [NEW]    │
     *   │ Exists — same byte size as live cert │ Skip file and keystore — cert unchanged [SKIP] │
     *   │ Exists — different byte size         │ Overwrite .cer + remove old alias + add [UPDATE]│
     *   └──────────────────────────────────────┴────────────────────────────────────────────────┘
     *
     * Cert file naming uses the domain hostname directly (dots preserved) so the file
     * is immediately traceable to its origin URL:
     *   exportedcerts/app.uat-opt.idfcfirstbank.com-cert-0.cer
     *
     * Keystore alias uses dots-replaced-with-dashes (JKS alias constraint):
     *   app-uat-opt-idfcfirstbank-com-0
     *
     * @param keyStore in-memory JKS to update
     * @param host     domain hostname
     * @param chain    live cert chain fetched from the server
     */
    private void exportAndSyncCertFiles(KeyStore keyStore,
                                         String host,
                                         List<X509Certificate> chain) {
        for (int i = 0; i < chain.size(); i++) {
            X509Certificate liveCert  = chain.get(i);

            // File: dots preserved → clearly maps back to the domain URL
            String fileName = host + "-cert-" + i + ".cer";
            Path   filePath = Paths.get(EXPORT_DIR, fileName);

            // Alias: dots replaced → JKS-safe alias
            String alias = host.replace(".", "-") + "-" + i;

            try {
                byte[] liveCertEncoded = liveCert.getEncoded();

                if (!Files.exists(filePath)) {
                    // ── Case 1: No .cer file on disk — first time import ──────
                    logger.info("IDFCSSLConfig : [NEW]    no file found — writing & importing | {}", fileName);
                    writeCertFile(filePath, liveCertEncoded);
                    addCertToKeyStore(keyStore, alias, liveCert);

                } else {
                    long diskSize = Files.size(filePath);
                    long liveSize = liveCertEncoded.length;

                    if (diskSize == liveSize) {
                        // ── Case 2: Same byte size — cert has not changed ─────
                        logger.info("IDFCSSLConfig : [SKIP]   cert unchanged ({}B) | {}", diskSize, fileName);

                    } else {
                        // ── Case 3: Different byte size — cert was rotated ────
                        logger.info("IDFCSSLConfig : [UPDATE] cert changed disk={}B live={}B — replacing | {}",
                                diskSize, liveSize, fileName);
                        writeCertFile(filePath, liveCertEncoded);
                        removeCertFromKeyStore(keyStore, alias);
                        addCertToKeyStore(keyStore, alias, liveCert);
                    }
                }

            } catch (Exception e) {
                logger.error("IDFCSSLConfig : error syncing cert[{}] for {} — {}", i, host, e.getMessage());
            }
        }
    }

    // ── Step 3 helpers ────────────────────────────────────────────────────────

    /**
     * Writes a DER-encoded certificate as a PEM .cer file to disk.
     * Equivalent to: Chrome → lock icon → Certificate → Export as Base64 .cer
     */
    private void writeCertFile(Path filePath, byte[] encoded) throws IOException {
        String pem = "-----BEGIN CERTIFICATE-----\n"
                + Base64.getMimeEncoder(64, new byte[]{'\n'}).encodeToString(encoded)
                + "\n-----END CERTIFICATE-----\n";
        Files.writeString(filePath, pem);
        logger.info("IDFCSSLConfig :          wrote → {}", filePath.toAbsolutePath());
    }

    /**
     * Adds a certificate to the keystore under the given alias.
     * Skips silently if alias already present (guard against duplicate adds).
     */
    private void addCertToKeyStore(KeyStore keyStore,
                                    String alias,
                                    X509Certificate cert) throws KeyStoreException {
        if (!keyStore.containsAlias(alias)) {
            keyStore.setCertificateEntry(alias, cert);
            logger.info("IDFCSSLConfig :          keystore ← added '{}' | subject: {}",
                    alias, cert.getSubjectDN().getName());
        } else {
            logger.debug("IDFCSSLConfig :          alias '{}' already present — skipping add", alias);
        }
    }

    /**
     * Removes a certificate alias from the keystore.
     * Called when a cert has changed (different byte size detected on disk).
     * Skips silently if alias not present.
     */
    private void removeCertFromKeyStore(KeyStore keyStore, String alias) throws KeyStoreException {
        if (keyStore.containsAlias(alias)) {
            keyStore.deleteEntry(alias);
            logger.info("IDFCSSLConfig :          keystore ✕ removed old alias '{}'", alias);
        } else {
            logger.debug("IDFCSSLConfig :          alias '{}' not in keystore — nothing to remove", alias);
        }
    }

    // ── Step 4 — Persist JKS ─────────────────────────────────────────────────

    /**
     * Writes the in-memory KeyStore to disk as a JKS file after all domains
     * have been processed. Always overwrites to stay in sync with in-memory state.
     *
     * Output: exportedcerts/combined-truststore.jks
     *
     * Equivalent to running:
     *   keytool -import -alias <alias> -keystore combined-truststore.jks
     *           -file <cert>.cer -storepass re@ZscalerDev2025 -noprompt
     */
    private void exportTrustStoreJks(KeyStore keyStore) {
        Path jksPath = Paths.get(EXPORT_DIR, "combined-truststore.jks");
        try (FileOutputStream fos = new FileOutputStream(jksPath.toFile())) {
            keyStore.store(fos, TRUSTSTORE_PASSWORD.toCharArray());
            logger.info("IDFCSSLConfig : exported combined truststore → {}", jksPath.toAbsolutePath());
        } catch (Exception e) {
            logger.error("IDFCSSLConfig : failed to export truststore JKS — {}", e.getMessage());
        }
    }

    // ── Utility ───────────────────────────────────────────────────────────────

    /**
     * Splits a comma-separated string of domain entries, trims each, drops blanks.
     *
     * Input : "app.uat-opt.idfcfirstbank.com, api-uat2.royalenfield.com, internal.local:8443"
     * Output: ["app.uat-opt.idfcfirstbank.com", "api-uat2.royalenfield.com", "internal.local:8443"]
     */
    private List<String> parseDomains(String raw) {
        List<String> result = new ArrayList<>();
        if (raw == null || raw.isBlank()) return result;
        for (String part : raw.split(",")) {
            String trimmed = part.trim();
            if (!trimmed.isEmpty()) result.add(trimmed);
        }
        return result;
    }
}
```


#### JOSN Object mapper

JSON To Object
```java
File file = new File(payLoadJsonFile);
ObjectMapper mapper = new com.fasterxml.jackson.databind.ObjectMapper();
//mapper.setSerializationInclusion(Include.NON_NULL);
Employee resultUser = mapper.readValue(file, new com.fasterxml.jackson.core.type.TypeReference<Employee>(){});
```

Object To JSON
```java
File file = new File(payLoadJsonFile);
ObjectMapper mapper = new com.fasterxml.jackson.databind.ObjectMapper();
//mapper.setSerializationInclusion(Include.NON_NULL);
Employee resultUser = mapper.readValue(file, new com.fasterxml.jackson.core.type.TypeReference<Employee>(){});
```

#### Threads

 * `execute(Runnable task):void` crates new thread but not blocks main thread or caller thread as this method return void.
 * `submit(Callable<?>):Future<?>`, `submit(Runnable):Future<?>` crates new thread and blocks main thread when you are using `future.get()`.

```java
public interface Runnable { | public interface Callable<Object> {
    public void run();      |     public Object call() throws Exception;
}                           | }

ExecutorService executor = Executors.newFixedThreadPool(4);
  Future<?> f1r = executor.submit( new RunnableTask(5) );
  // Waits until pool-thread complete, return null upon successful completion.
  System.out.println("F1R : "+ f1r.get());

  Future<Integer> f1c = executor.submit( new CallableTask(5) );
  // Waits until pool-thread complete, returns the result.
  System.out.println("F1C : "+ f1c.get());

executor.shutdown();
```


#### Java 8

#### Stream API

> **_The Streams API will internally decompose your query to leverage the multiple cores on your computer._**

To summarize what we’ve learned so far, working with streams, in general, involves three things: 

 * A datasource (such as a collection) on which to perform a query
 * A chain of intermediate operations, which form a stream pipeline
 * One terminal operation, which executes the stream pipeline and produces a result 

> Intermediate Operation: map(predicate), filter(funciton), sorted(comparator)

Comparator <sup>[Comparable vs comparator](https://stackoverflow.com/a/31244596/5081877), [java8 lambda](https://stackoverflow.com/a/46075163/5081877)</sup>
```java
Collections.sort(names, (s1, s2) -> s1.compareTo(s2));
Collections.sort( empList, Comparator.comparing( Employee::getCreationTime )
                                     .thenComparing( Employee::getName ));

Comparator<Emp> comparingSal = Comparator.comparing( Emp::getSal );       // reversed()
Comparator<Emp> comparingName = Comparator.comparing( Emp::getName );
Comparator<Emp> thenComparing = comparingSal.thenComparing( comparingName ); // thenComparing( ... )
List<Emp> collectNames = list.stream().sorted( comparingName ).collect( Collectors.toList() );

List<Emp> collectSal = list.stream().sorted( comparingSal.reversed() )
                                    .limit(3).collect(Collectors.toList());

list.steam().collect( Collectors.maxBy( Comparator.comparingDouble( Emp::getSal ) ) );
```

Counts the frequencies of the given list of words.
```java
Map<String, Long>    mapGroup = wordsList.stream().collect( Collectors.groupingBy(Function.identity(), Collectors.counting() ));
Map<String, Integer> mapGroup = wordsList.stream().collect( Collectors.groupingBy(Function.identity(), Collectors.summingInt(e -> 1) ));

boolean hasDuplicates = mapGroup.entrySet().stream().anyMatch( entry -> entry.getValue() > 1 );
```

List of [Distinct Employees based on EMP-ID](https://stackoverflow.com/a/49744772/5081877)
```java
Set<Integer> idSet = new HashSet<>();
List<Emp> employeesDistinctById = empList.stream()
            .filter(e -> idSet.add(e.getId()))
            .collect(Collectors.toList());
System.out.println(employeesDistinctById);
```

Employee List - [Department wise max salary](https://stackoverflow.com/q/36040945/5081877)
```java
Map<String, Optional<Emp>> mapMaxSalByDept= empList.stream().collect(
        Collectors.groupingBy( Emp::getDepartment, 
                //Collectors.reducing( BinaryOperator.maxBy(Comparator.comparing(Emp::getSal)) )));
                Collectors.maxBy( Comparator.comparingInt(Emp::getSal) )));

Map<String, Emp> mapMaxSalByDept2= empList.stream().collect(
        Collectors.groupingBy( Emp::getDepartment, 
                Collectors.collectingAndThen( Collectors.maxBy( Comparator.comparingInt(Emp::getSal) ), Optional::get ) ));

Map<String, Emp> topEmployees = empList.stream()
                .collect( Collectors.toMap( e -> e.department, e -> e, BinaryOperator.maxBy(Comparator.comparingInt(e -> e.sal)) ) );

Stream<Emp> mapMaxSal_Nth= empList.stream().sorted(Comparator.comparing(Emp::getSal).reversed()).limit(3).skip(2);

```

```java
String str    = "Hello World";
int strLength = str.length();
IntFunction<String> reverseMapper = (i) -> Character.toString( ( str.charAt( strLength -1 - i) ) );

String reverseString = IntStream.range(0, strLength) // for (int i = 0; i < strLength ; i++) { ... }
		.mapToObj( reverseMapper )                 // array[ lastElement ]
		.collect(Collectors.joining())             // Joining stream of elements together into a String.
		.toString();                               // This object (which is already a string!) is itself returned.

int[] arr2 = {5, 6, 7, 2, 8, 0};
List<Integer> arr2List = Arrays.stream( arr2 )
		               .mapToObj( i -> i )  // int to Integer (AutoBoxing)
		               .collect(Collectors.toList());

StringJoiner joinNames = new StringJoiner(",", "[", "]");   // passing comma(,) and square-brackets as delimiter   
joinNames.add("Yash");
joinNames.add("Yash777");
```

```java
Stream.of(1, 2, 3, 4, 5)          // Stream source
    .filter(x -> x % 2 == 0)      // Intermediate operation  .map(String::toUpperCase)
    .collect(Collectors.toList()) // Terminal operation      .forEach( n -> System.out.println( n.toUpperCase() ) ); .forEach( System.out::println );

Predicate<Integer>            isEven      = (value) -> value % 2 == 0;
BiPredicate<Integer, Integer> isDivisible = (a, b) -> a % b == 0;


List<Integer> list2 = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5, 6, 6));
int reduceSum = list2.stream()
                     .reduce(0, (value, sum) -> sum += value); // 27
int mapSum = list2.stream()
                  .mapToInt(i -> i).sum(); // 27
long count = list2.stream()
                  .count(); // 7

```

```java
Optional.ofNullable(list)
            .orElseGet(ArrayList::new)
            .stream()

Map<Integer, Long> mapRepeatedCount = list.stream()
                                          .collect(Collectors.groupingBy(Function.identity(), Collectors.counting()));

Map<String, List<Emp>> res = empList.stream()
                                    .collect(Collectors.groupingBy(Emp::getCountry));
        
Map<String, Map<String, List<Emp>>> res2 = empList.stream()
                                                  .collect( Collectors.groupingBy(Emp::getCountry, Collectors.groupingBy(Emp::getState) ) );

Map<Integer, String> result = map.entrySet().stream()
    //.sorted(Map.Entry.comparingByKey()) //.sorted(Map.Entry.comparingByValue())
    .sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))  // HashMap
    //.sorted(Map.Entry.<String, Integer>comparingByValue().reversed()) //LinkedHashMap
    
    //.collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (oldValue, newValue) -> oldValue, LinkedHashMap::new)); // sorted stream map
    .collect(Collectors.toMap(k -> k.getKey(), e -> (String) e.getValue())); // Normal Map
```

> model name might appear anywhere in the review/feedback text, not just at the beginning.

```java
List<String> model = Arrays.asList("samsung", "Iphone", "LG");
List<String> review = Arrays.asList( // Feedback
        "samsung review ...", "jjdj LG review ...", "hai samsung review ...",
        "d jjdjd LG review ...", "Iphone review ..."
        );
        
Map<String, Long> reviewCounts = review.stream()
        .filter(str -> model.stream().anyMatch(str::contains)) // keep only reviews related to models in the list
        .collect(Collectors.groupingBy(
                str -> model.stream().filter(str::contains).findFirst().get(), // extract the model name from the review text
                HashMap::new, // use a HashMap as the result map
                Collectors.counting())); // count the number of reviews for each model
System.out.println(reviewCounts); // {samsung=2, Iphone=1, LG=2}

Map<String, Long> reviewCounts2 = model.stream()
        .filter(modelName -> review.stream().anyMatch(str -> str.contains(modelName))) // keep only models that have related reviews
        .collect(Collectors.toMap(
                modelName -> modelName,
                modelName -> review.stream().filter(str -> str.contains(modelName)).count())); // count the number of reviews for each model
System.out.println(reviewCounts2); // {samsung=2, Iphone=1, LG=2}

Map<String, Long> sortedReviewCounts = reviewCounts.entrySet().stream()
        //.sorted(Map.Entry.comparingByValue(Comparator.reverseOrder()))
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed()) // sort by value in reverse order
        .collect(Collectors.toMap(Map.Entry::getKey, Map.Entry::getValue, (oldValue, newValue) -> oldValue, LinkedHashMap::new));
                      // put the entries in a LinkedHashMap to preserve the order

System.out.println(sortedReviewCounts); // {samsung=2, LG=2, Iphone=1}
```
