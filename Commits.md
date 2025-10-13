
IPv4 vs IPV6
https://www.youtube.com/watch?v=ThdO9beHhpA&ab_channel=PowerCertAnimatedVideos

Public vs Private IP Address (NAT{Network address translation} - is what that translates a set of ip adress to another set of ip address)
https://www.youtube.com/watch?v=po8ZFG0Xc4Q&ab_channel=PowerCertAnimatedVideos

Subnet Mask - Explained (CIDR classless inter domain routing with slash notation) 192.168.1.0/24 or /8
https://www.youtube.com/watch?v=s_Ntt6eTn94&ab_channel=PowerCertAnimatedVideos


Telugu:
Learn AWS VPC in 30 minutes || VPC Introduction || AWS Networking || In Telugu || Rakesh Taninki
https://www.youtube.com/watch?v=bh0bi7ot414&list=PLCo6vu1MhylYJC-uBOeEif2HDSEocTpOl&ab_channel=RakeshTaninki

https://www.youtube.com/watch?v=g2lPI_ab_aM&ab_channel=RakeshTaninki

AWS Network Firewall : 
 https://www.youtube.com/watch?v=j599Irl_kn0
 https://www.youtube.com/watch?v=sLnXHOkaNTk

How to use AWS WAF (Web application firewall)/Web ACL? : https://www.youtube.com/watch?v=FHRXXrQ765M
Mastering AWS: NAT Gateway Setup in Your VPC : https://www.youtube.com/watch?v=ydxEeVAqVdo


-----


```
chrome.exe --disable-web-security --user-data-dir=D:\Vorwork_DSPRO\Chrome_Disabled_Security
```

If you want Swagger/OpenAPI annotations to work, add these to your pom.xml:
```xml
<dependency>
    <groupId>org.springdoc</groupId>
    <artifactId>springdoc-openapi-ui</artifactId>
    <version>1.7.0</version>
</dependency>
```

```java
package com.github.yash777.basic;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.ObjectMapper;
import com.fasterxml.jackson.databind.SerializationFeature;

/**
 * Utility class for JSON-related operations.
 */
public class JsonUtil {

    private static final ObjectMapper mapper = new ObjectMapper()
            .enable(SerializationFeature.INDENT_OUTPUT);

    /**
     * Converts any object to a pretty-printed JSON string.
     *
     * @param obj the object to convert
     * @return pretty JSON string
     */
    public static String toPrettyJson(Object obj) {
        try {
            return mapper.writerWithDefaultPrettyPrinter().writeValueAsString(obj);
        } catch (JsonProcessingException e) {
            return "Failed to convert object to JSON: " + e.getMessage();
        }
    }
}
```

```java
package com.github.yash777.basic;

/**
 * Demonstrates the difference between {@code instanceof} and {@code Class.isAssignableFrom(...)} in Java.
 *
 * <p><strong>Explanation & When to Use Which</strong></p>
 *
 * <p><strong>instanceof</strong></p>
 * <ul>
 *     <li>Simple, concise, safe with {@code null} (if object is {@code null}, {@code instanceof} returns {@code false}).</li>
 *     <li>But you must know the type (on the right side) at compile time.</li>
 *     <li>You cannot write {@code if (obj instanceof cls)} where {@code cls} is a {@code Class<?>} variable.</li>
 *     <li>Best used when you are working with known types.</li>
 * </ul>
 *
 * <p><strong>Class.isAssignableFrom(...)</strong></p>
 * <ul>
 *     <li>More dynamic. You call it on a {@code Class<?>} and pass another {@code Class<?>} argument, so you can decide types at runtime.</li>
 *     <li>{@code A.class.isAssignableFrom(B.class)} returns {@code true} if {@code B} is the same as {@code A}, or a subclass
 *     (or implements {@code A}, if {@code A} is an interface).</li>
 *     <li>But if you do {@code someClass.isAssignableFrom(obj.getClass())}, and {@code obj} is {@code null},
 *     that will throw a {@code NullPointerException} if you don’t guard it.</li>
 *     <li>Also, {@code cls.isInstance(obj)} is kind of the dynamic equivalent of {@code instanceof} (returns {@code false} for {@code null}).</li>
 * </ul>
 */
public class TypeCheckDemo {
	
	interface Animal { void speak(); }
	
	static class Dog implements Animal {
		@Override public void speak() { System.out.println("Woof"); }
	}
	
	static class Cat implements Animal {
		@Override public void speak() { System.out.println("Meow"); }
	}
	
	static class Bulldog extends Dog {
		@Override public void speak() { System.out.println("Gruff"); }
	}
	
	public static void main(String[] args) {
		Object obj1 = new Dog();
		Object obj2 = new Cat();
		Object obj3 = new Bulldog();
		
		// Using instanceof — you must know the type at compile time
		if (obj1 instanceof Dog) {
			System.out.println("obj1 is a Dog (instanceof)");
		}
		if (obj2 instanceof Animal) {
			System.out.println("obj2 is an Animal (instanceof)");
		}
		if (obj3 instanceof Dog) {
			System.out.println("obj3 is a Dog (instanceof) — true because Bulldog extends Dog");
		}
		
		// Null check with instanceof is safe
		Object objNull = null;
		if (objNull instanceof Dog) {
			System.out.println("this won’t print");
		} else {
			System.out.println("objNull instanceof Dog is false");
		}
		
		// Using Class.isAssignableFrom — useful when types are dynamic
		Class<?> dogClass = Dog.class;
		Class<?> bulldogClass = Bulldog.class;
		Class<?> catClass = Cat.class;
		
		// Check class hierarchy: can a Dog reference accept a Bulldog?
		if (dogClass.isAssignableFrom(bulldogClass)) {
			System.out.println("Dog.class.isAssignableFrom(Bulldog.class) => true");
		}
		if (dogClass.isAssignableFrom(catClass)) {
			System.out.println("Dog.class.isAssignableFrom(Cat.class) => true??");
		} else {
			System.out.println("Dog.class.isAssignableFrom(Cat.class) => false");
		}
		
		// Checking actual object’s class via isAssignableFrom
		if (Animal.class.isAssignableFrom(obj3.getClass())) {
			System.out.println("obj3's class is assignment-compatible with Animal");
		}
		
		// A more general dynamic version (when you don't know the type at compile time)
		testType(obj1, Dog.class);
		testType(obj2, Dog.class);
		testType(obj3, Animal.class);
	}
	
	/**
	 * Checks at runtime whether the passed object is an instance of the given class,
	 * using both {@code isAssignableFrom()} and {@code isInstance()}.
	 *
	 * @param obj   object to check
	 * @param cls   class to check against
	 */
	public static void testType(Object obj, Class<?> cls) {
		System.out.println("----");
		System.out.println("Testing obj = " + obj + " against " + cls.getSimpleName());
		
		if (obj != null && cls.isAssignableFrom(obj.getClass())) {
			System.out.println("  via isAssignableFrom: YES, obj is instance of " + cls.getSimpleName());
		} else {
			System.out.println("  via isAssignableFrom: NO");
		}
		
		// Alternative dynamic instanceof
		if (cls.isInstance(obj)) {
			System.out.println("  via cls.isInstance(obj): YES");
		} else {
			System.out.println("  via cls.isInstance(obj): NO");
		}
	}
}
```

```java
Selected Car Data: CarSelectiveFieldMapper.Car(id=CAR123, name=Tesla Model S, engine=null, tyres=CarSelectiveFieldMapper.SparePart(partId=TYR789, cost=2000.0), brakes=null, price=0.0)
Selected Car Data: {
  "id" : "CAR123",
  "name" : "Tesla Model S",
  "engine" : null,
  "tyres" : {
    "partId" : "TYR789",
    "cost" : 2000.0
  },
  "brakes" : null,
  "price" : 0.0
}
Selected Car Data: CarSelectiveFieldMapper.Car(id=null, name=Tesla Model S, engine=null, tyres=null, brakes=null, price=0.0)
Selected Car Data: {
  "id" : null,
  "name" : "Tesla Model S",
  "engine" : null,
  "tyres" : null,
  "brakes" : null,
  "price" : 0.0
}
```

```java
package com.github.yash777.commons.file;

import java.io.*;
import java.util.*;

import com.opencsv.CSVReader;

/**
 * ✅ Demonstrates reading UTF-8 encoded CSV files using two approaches:
 * 
 * <ul>
 *   <li><b>BufferedReader + String.split()</b> - Basic approach. Does NOT handle quoted fields correctly.</li>
 *   <li><b>OpenCSV CSVReader</b> - Robust parser. Correctly handles quoted values, embedded commas, and UTF-8 characters.</li>
 * </ul>
 * 
 * <h2>📄 Example CSV Content (utf8Data.csv)</h2>
 * <pre>{@code
 * email,state,country,phone,name
 * "juan@example,com",Madrid,España,1234567890,Juan Álvarez
 * rama@example.com,తెలంగాణ,భారత్,9876543210,రామకృష్ణ
 * }</pre>
 * 
 * <h3>⚠️ Common Mismatch Example</h3>
 * <ul>
 *   <li>"juan@example.com" → ✅ Parsed correctly by both BufferedReader and CSVReader</li>
 *   <li>"juan@example,com" → ❌ Incorrectly split by BufferedReader due to comma inside quotes</li>
 * </ul>
 *
 * <h3>💡 Recommendation:</h3>
 * Always use <b>OpenCSV's CSVReader</b> for reading real-world CSVs containing:
 * <ul>
 *   <li>Quoted fields</li>
 *   <li>Special characters (emojis, non-English scripts)</li>
 *   <li>Embedded commas or newlines in fields</li>
 * </ul>
 */
public class CsvParserComparison {
	//Emphasizes the comparison between BufferedReader and CSVReader
	public static void main(String[] args) {
		String filePath = CsvParserComparison.class.getClassLoader()
				.getResource("utf8Data.csv")
				.getPath();
		
		System.out.println("📂 File path: " + filePath);
		
		// ❌ Using BufferedReader - not quote-aware
		List<Map<String, String>> csvDataRaw = readUsingBufferedReader(filePath, true);
		System.out.println("🔎 Parsed using BufferedReader (⚠️ not quote-safe):");
		display(csvDataRaw);
		
		// ✅ Using OpenCSV - quote-aware
		List<Map<String, String>> csvDataParsed = readUsingCsvReader(filePath, true);
		System.out.println("✅ Parsed using CSVReader (quote-safe, UTF-8 safe):");
		display(csvDataParsed);
	}
	
	public static List<Map<String, String>> readUsingBufferedReader(String filePath, boolean keysLowerCase) {
		List<Map<String, String>> csvData = new ArrayList<>();
		
		try (BufferedReader br = new BufferedReader(new InputStreamReader(
				new FileInputStream(filePath), java.nio.charset.StandardCharsets.UTF_8))) {
			
			String headerLine = br.readLine();
			if (headerLine == null) throw new RuntimeException("CSV file is empty!");
			
			// Remove UTF-8 BOM if present
			headerLine = headerLine.replace("\uFEFF", "");
			
			String[] headers = Arrays.stream(headerLine.split(","))
					.map(String::trim)
					.toArray(String[]::new);
			
			String line;
			while ((line = br.readLine()) != null) {
				String[] values = line.split(","); // ❌ Not safe for quoted fields
				Map<String, String> row = new LinkedHashMap<>();
				for (int i = 0; i < headers.length; i++) {
					String key = keysLowerCase ? headers[i].toLowerCase() : headers[i];
					String value = (i < values.length) ? values[i].trim() : "";
					row.put(key, value);
				}
				csvData.add(row);
			}
		} catch (IOException e) {
			e.printStackTrace();
		}
		
		return csvData;
	}
	
	public static List<Map<String, String>> readUsingCsvReader(String filePath, boolean keysLowerCase) {
		List<Map<String, String>> result = new ArrayList<>();
		
		try (CSVReader reader = new CSVReader(
				new InputStreamReader(new FileInputStream(filePath), java.nio.charset.StandardCharsets.UTF_8))) {
			
			String[] headers = reader.readNext();
			if (headers == null) throw new RuntimeException("CSV is empty");
			
			String[] line;
			while ((line = reader.readNext()) != null) {
				Map<String, String> row = new LinkedHashMap<>();
				for (int i = 0; i < headers.length; i++) {
					String key = keysLowerCase ? headers[i].trim().toLowerCase() : headers[i].trim();
					String value = (i < line.length) ? line[i].trim() : "";
					row.put(key, value);
				}
				result.add(row);
			}
			
		} catch (Exception e) {
			e.printStackTrace();
		}
		
		return result;
	}
	
	public static void display(List<Map<String, String>> csvData) {
		System.out.println("📋 ---- CSV Data ----");
		for (Map<String, String> row : csvData) {
			System.out.println("Row: " + row);
		}
		
		if (!csvData.isEmpty()) {
			Map<String, String> row = csvData.get(0);
			System.out.println("🔑 Keys: " + row.keySet());
			
			// Example field access
			if (row.containsKey("email")) System.out.println("📧 Email: " + row.get("email"));
			if (row.containsKey("state")) System.out.println("🏙️ State: " + row.get("state"));
			if (row.containsKey("country")) System.out.println("🌍 Country: " + row.get("country"));
			if (row.containsKey("phone")) System.out.println("📞 Phone: " + row.get("phone"));
		}
	}
}
```