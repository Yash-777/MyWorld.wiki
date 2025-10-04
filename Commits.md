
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
package com.github.yash777.myworld.api.online;

import io.swagger.v3.oas.annotations.Parameter;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;

/**
 * 📊 Text Analysis REST API
 *
 * This endpoint allows you to analyze input text for:
 * - Total characters (with and without spaces)
 * - Number of words
 * - Number of sentences
 * - Number of spaces
 * - Number of paragraphs
 *
 * 🔗 Online tools for reference:
 * - https://www.charactercountonline.com/
 * - https://www.grammarly.com/character-counter
 * - https://quillbot.com/character-counter
 *
 * 🧪 Example usage:
 * ```
 * GET /text/character-counter?input=Hello+world!+Welcome+to+Java.
 * ```
 *
 * @author yashwanth
 */
@RestController
@RequestMapping("/text")
public class TextAnalysisController {
	
	/**
	 * Analyze the given input text and return text metrics.
	 *
	 * @param input The text to be analyzed.
	 * @return A map containing character, word, space, sentence, and paragraph counts.
	 */
	@GetMapping("/character-counter")
	public Map<String, Object> analyzeText(
			@Parameter(
					description = "Text input to be analyzed",
					example = "Hello world! Welcome to Java."
					)
			@RequestParam String input
			) {
		Map<String, Object> result = new HashMap<>();
		
		if (input == null || input.isBlank()) {
			result.put("error", "Input text cannot be empty.");
			return result;
		}
		
		String trimmedInput = input.trim();
		
		int totalChars = trimmedInput.length(); // Including spaces
		int charCount = trimmedInput.replaceAll("\\s", "").length(); // Excluding all whitespace
		int spaceCount = totalChars - charCount;
		int wordCount = trimmedInput.split("\\s+").length;
		
		// Sentences counted using punctuation delimiters (., !, ?) followed by space or end of line
		int sentenceCount = trimmedInput.split("[.!?](\\s|$)").length;
		if (trimmedInput.isEmpty()) sentenceCount = 0;
		
		// Paragraphs separated by two or more newlines
		int paragraphCount = trimmedInput.split("(?m)(\\r?\\n){2,}").length;
		
		result.put("Words", wordCount);
		result.put("Characters without spaces", charCount);
		result.put("Spaces", spaceCount);
		result.put("Characters with spaces", totalChars);
		result.put("Sentences", sentenceCount);
		result.put("Paragraphs", paragraphCount);
		
		return result;
	}
	
	/**
	 * Standalone method to test text analysis logic without Spring Boot.
	 */
	public static void main(String[] args) {
		TextAnalysisController analyzer = new TextAnalysisController();
		
		System.out.println("🔹 Simple Sentence:");
		System.out.println(analyzer.analyzeText("Hello world! Welcome to Java."));
		
		System.out.println("\n🔹 Short Paragraph:");
		System.out.println(analyzer.analyzeText(
				"The quick brown fox jumps over the lazy dog. This sentence contains all the letters of the English alphabet."
				));
		
		String multiParagraph = """
                It was a bright cold day in April, and the clocks were striking thirteen. Winston Smith, his chin nuzzled into his breast in an effort to escape the vile wind, slipped quickly through the glass doors of Victory Mansions.
				
                He was not quickly enough to prevent a swirl of gritty dust from entering along with him.
                """;
		
		System.out.println("\n🔹 Multiple Paragraphs:");
		System.out.println(analyzer.analyzeText(multiParagraph));
		
		System.out.println("\n🔹 Technical Description:");
		System.out.println(analyzer.analyzeText(
				"In Java, the ObjectMapper class from the Jackson library is used to serialize Java objects into JSON and deserialize JSON into Java objects. It provides methods like writeValueAsString() and readValue() for conversion."
				));
		
		System.out.println("\n🔹 Lorem Ipsum Paragraph:");
		System.out.println(analyzer.analyzeText(
				"Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat."
				));
	}
}
```

XML

```java
package com.github.yash777.myworld.api.online;

import java.io.ByteArrayInputStream;
import java.io.IOException;

import javax.xml.parsers.DocumentBuilder;
import javax.xml.parsers.DocumentBuilderFactory;
import javax.xml.parsers.ParserConfigurationException;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.w3c.dom.Document;
import org.w3c.dom.Element;
import org.w3c.dom.NodeList;
import org.xml.sax.SAXException;

import io.swagger.v3.oas.annotations.Parameter;

/**
 * ✅ XML Validator API
 * 
 * This controller provides endpoints and utility methods to:
 * 
 * <ul>
 * <li>✔ Validate raw XML input and return a single-line (minified) version</li>
 * <li>📦 Extract Maven-style dependencies: <code>groupId</code>, <code>artifactId</code>, <code>version</code>, <code>classifier</code></li>
 * <li>🧪 Support standalone execution from <code>main()</code> method for CLI testing</li>
 * </ul>
 * 
 * 🔍 Test your XML online:
 * 
 * <ul>
 * <li><a href="https://www.freeformatter.com/xml-validator-xsd.html">FreeFormatter XML Validator</a></li>
 * <li><a href="https://xmlgrid.net/">XML Grid Editor</a></li>
 * <li><a href="https://codebeautify.org/xmlvalidator">CodeBeautify XML Validator</a></li>
 * </ul>
 * 
 * 📌 Usage Modes:
 * 
 * <ul>
 * <li>✅ Spring Boot REST endpoint (via <code>@RestController</code>)</li>
 * <li>✅ Standalone Java app via <code>main()</code> method</li>
 * </ul>
 * 
 * @author yashwanth
*/
@RestController
@RequestMapping("/xml")
public class XmlValidatorController {
	
	/**
	 * Validate XML and return single-line version or error message.
	 *
	 * @param xmlInput The XML content as string
	 * @return Compact XML string or error message
	 */
	@PostMapping("/validate")
	public String validateXml(
			@Parameter(description = "XML input", example = """
			<user>
				<name>Yash</name>
			</user>
			""")
			@RequestParam(required = false)
			String xmlInput
			) {
		try {
			DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
			DocumentBuilder builder = factory.newDocumentBuilder();
			Document doc = builder.parse(new ByteArrayInputStream(xmlInput.getBytes()));
			doc.getDocumentElement().normalize();
			
			// Minify XML (remove newlines, extra spaces)
			return xmlInput.replaceAll("\n+", " ").replaceAll("\\s+", " ").trim();
		} catch (ParserConfigurationException | SAXException | IOException e) {
			return "❌ Invalid XML: " + e.getMessage();
		}
	}
	
	/**
	 * Standalone Java method for testing XML validation and Maven dependency parsing.
	 */
	public static void main(String[] args) {
		// Java 15+ required for text blocks
		String xmlInput = """
		<dependencies>
			<dependency>
				<groupId>org.hibernate.orm</groupId>
				<artifactId>hibernate-jcache</artifactId>
				<version>${hibernate.version}</version>
			</dependency>
			<dependency>
				<groupId>org.ehcache</groupId>
				<artifactId>ehcache</artifactId>
				<version>${ehcache3.version}</version>
				<classifier>jakarta</classifier>
			</dependency>
			<dependency>
				<groupId>org.springdoc</groupId>
				<artifactId>springdoc-openapi-ui</artifactId>
				<version>1.7.0</version>
			</dependency>
		</dependencies>
		""";

		
		XmlValidatorController controller = new XmlValidatorController();
		System.out.println("✅ Minified XML:\n" + controller.validateXml(xmlInput));
		
		System.out.println("\n📦 Extracted Maven Dependencies:");
		extractDependencies(xmlInput);
	}
	
	/**
	 * Parse Maven-style <dependency> entries and print structured output.
	 */
	public static void extractDependencies(String xmlInput) {
		try {
			DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
			DocumentBuilder builder = factory.newDocumentBuilder();
			Document doc = builder.parse(new ByteArrayInputStream(xmlInput.getBytes()));
			doc.getDocumentElement().normalize();
			
			NodeList dependencies = doc.getElementsByTagName("dependency");
			for (int i = 0; i < dependencies.getLength(); i++) {
				Element dep = (Element) dependencies.item(i);
				String groupId = dep.getElementsByTagName("groupId").item(0).getTextContent();
				String artifactId = dep.getElementsByTagName("artifactId").item(0).getTextContent();
				String version = dep.getElementsByTagName("version").item(0).getTextContent();
				NodeList classifierNode = dep.getElementsByTagName("classifier");
				String classifier = classifierNode.getLength() > 0 ? classifierNode.item(0).getTextContent() : "";
				System.out.println(groupId + " : " + artifactId + " : " + version + (classifier.isEmpty() ? "" : " : " + classifier));
			}
		} catch (Exception e) {
			System.err.println("❌ Error parsing dependencies: " + e.getMessage());
		}
	}
}
```

```java
package com.github.yash777.myworld.api.online;

import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;

import com.fasterxml.jackson.core.JsonProcessingException;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

import io.swagger.v3.oas.annotations.Parameter;

/**
 * 
 * ✅ JSON Validator API
 * 
 * This controller exposes functionality to:
 * 
 * <ul>
 * <li>✔ Validate a raw JSON string dynamically using Jackson</li>
 * <li>📦 Return a compact single-line version of the JSON if it's valid</li>
 * <li>❌ Return a clear, user-friendly error message if invalid (includes line/column info)</li>
 * </ul>
 * 
 * 🔍 Test your JSON online:
 * 
 * <ul>
 * <li><a href="https://jsonlint.com/">JSONLint</a></li>
 * <li><a href="https://jsonformatter.org/">JSON Formatter</a></li>
 * <li><a href="https://codebeautify.org/jsonvalidator">CodeBeautify Validator</a></li>
 * </ul>
 * 
 * 📌 Usage Modes:
 * 
 * <ul>
 * <li>✅ Spring Boot REST endpoint (via <code>@RestController</code>)</li>
 * <li>✅ Standalone Java CLI via <code>main()</code> method</li>
 * </ul>
 * 
 * @author yashwanth
 */
@RestController
@RequestMapping("/json")
public class JsonValidatorController {
	
	private final ObjectMapper objectMapper;
	
	public JsonValidatorController() {
		objectMapper = new ObjectMapper();
		objectMapper.configure(com.fasterxml.jackson.databind.DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
		objectMapper.configure(com.fasterxml.jackson.databind.SerializationFeature.WRITE_DATES_AS_TIMESTAMPS, false);
		objectMapper.setSerializationInclusion(com.fasterxml.jackson.annotation.JsonInclude.Include.NON_NULL);
	}
	
	/**
	 * Validate JSON and return compact single-line JSON or error message.
	 *
	 * @param jsonInput The input JSON string
	 * @return Compact JSON or error message
	 */
	@PostMapping("/validate")
	public String validateJson(
			@Parameter(description = "Raw JSON string", example = """
			{
				"name": "Yash",
				"age": 30
			}
			""")
			@RequestParam(required = false)
			String jsonInput
			) {
		try {
			JsonNode jsonNode = objectMapper.readTree(jsonInput);
			return objectMapper.writeValueAsString(jsonNode);
		} catch (JsonProcessingException e) {
			return "❌ Invalid JSON at line " + e.getLocation().getLineNr()
					+ ", column " + e.getLocation().getColumnNr()
					+ ": " + e.getOriginalMessage();
		}
	}
	
	/**
	 * Standalone Java main method for testing JSON validation.
	 */
	public static void main(String[] args) {
		JsonValidatorController validator = new JsonValidatorController();
		
		// ✅ Valid JSON using text block
		String validJson = """
		{
			"id": 101,
			"name": "Alice",
			"dob": "2025-10-04T10:15:30"
		}
		""";
		System.out.println("✅ Valid JSON:\n" + validator.validateJson(validJson));
		
		// ❌ Invalid JSON using text block (missing closing brace)
		String invalidJson = """
		{
			"id": 102,
			"name": "Bob",
			"dob": "2025-10-04T10:15:30"
		""";
		System.out.println("❌ Invalid JSON:\n" + validator.validateJson(invalidJson));
	}
}
```