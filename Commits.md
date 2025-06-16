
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


-----

```properties
#🔧 Deployment Mode Switching Strategy (Optional Enhancement)
# * MyApplication              → For embedded web server/JAR deployment.
server.app.war.deployment=NO
# * MyApplicationWarDeployment → For WAR deployment in external servlet containers.
#server.app.war.deployment=YES
```

```java
package com.github.yash777.myworld.api;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.context.annotation.ComponentScan;

/**
 * Main entry point for a standalone or embedded web server deployment of the Spring Boot application.
 * <p>
 * This class is conditionally loaded only when the property
 * <strong>{@code server.app.war.deployment=NO}</strong> is set. It assumes that the application is
 * running in a mode that requires an embedded web server (like Tomcat), and not being deployed as a WAR file
 * inside a traditional servlet container.
 * </p>
 *
 * <p>
 * The {@code @SpringBootApplication} annotation combines:
 * <ul>
 *   <li>{@code @Configuration}</li>
 *   <li>{@code @EnableAutoConfiguration}</li>
 *   <li>{@code @ComponentScan}</li>
 * </ul>
 * </p>
 *
 * <p>
 * The {@link ComponentScan} is set to scan the package <code>com.github.yash777.myworld</code>,
 * allowing modular and child-project configurations to be auto-detected.
 * </p>
 *
 * <p>
 * When this class is enabled, Spring Boot attempts to start an embedded servlet container
 * (like Tomcat or Jetty). If the property <code>server.app.war.deployment=NO</code> is missing
 * or another conflicting configuration is active, the application may fail with:
 * </p>
 *
 * <pre>
 * org.springframework.boot.web.context.MissingWebServerFactoryBeanException:
 * No qualifying bean of type 'org.springframework.boot.web.servlet.server.ServletWebServerFactory' available
 * </pre>
 *
 * <p><strong>Purpose:</strong> This class supports standalone (non-WAR) deployment using an embedded web server.</p>
 *
 * @author Yash
 */
@SpringBootApplication
@ComponentScan(basePackages = "com.github.yash777.myworld") // Scans configuration classes of child modules
@ConditionalOnProperty(
    value = "server.app.war.deployment", 
    havingValue = "NO", 
    matchIfMissing = false
)
public class MyApplication {

    /**
     * Standard Spring Boot entry point for launching the application with an embedded web server.
     *
     * @param args Command-line arguments passed to the application.
     */
    public static void main(String[] args) {
        SpringApplication.run(MyApplication.class, args);
    }
}

/*
================================================================================
📝 Configuration Notes:

✔ Use this class when:
- You want to run the application as a standalone JAR with an embedded web server.
- You are NOT deploying it as a WAR file in an external servlet container.

🔧 Enable this class by setting the property:
    server.app.war.deployment=NO

❌ If this property is not set, and no other Spring Boot Application class is active,
   Spring Boot may fail with:

   org.springframework.boot.web.context.MissingWebServerFactoryBeanException:
   No qualifying bean of type 'ServletWebServerFactory' available

✅ Recommended Setup:
- Define `server.app.war.deployment=NO` in application.properties or pass as a runtime argument.
- Use in combination with `MyApplicationWarDeployment` class to switch between WAR and JAR modes.

================================================================================
*/
```

```java
package com.github.yash777.myworld.api;

import java.util.Properties;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.Banner.Mode;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.boot.web.servlet.support.SpringBootServletInitializer;
import org.springframework.context.annotation.ComponentScan;

/**
 * Main entry point for the WAR-based deployment of the Spring Boot application.
 * <p>
 * This class extends {@link SpringBootServletInitializer}, which allows the
 * application to be deployed as a traditional WAR file inside an external
 * servlet container like Tomcat, JBoss, or WebLogic.
 * </p>
 *
 * <p>
 * The application is conditionally enabled using {@link ConditionalOnProperty},
 * which checks the value of the property {@code server.app.war.deployment}.
 * When this property is set to {@code YES}, this class is active and initializes
 * a web application context. Otherwise, it is ignored.
 * </p>
 *
 * <p>
 * The {@link ComponentScan} annotation is configured to scan child modules or
 * packages starting with <code>com.github.yash777.myworld</code>.
 * </p>
 *
 * <p><b>IMPORTANT:</b> If {@code server.app.war.deployment=NO}, and this is the only
 * configuration class, Spring Boot will fail to start due to the missing embedded
 * web server configuration, leading to:
 * <pre>
 * org.springframework.boot.web.context.MissingWebServerFactoryBeanException
 * </pre>
 * </p>
 *
 * @author Yash
 */
@SpringBootApplication
@ComponentScan(basePackages = "com.github.yash777.myworld") // To scan configuration classes of child modules
@ConditionalOnProperty(
    value = "server.app.war.deployment", 
    havingValue = "YES", 
    matchIfMissing = false
)
public class MyApplicationWarDeployment extends SpringBootServletInitializer implements CommandLineRunner {

    /**
     * Entry point for the Spring Boot application.
     * This sets custom application properties and disables the Spring Boot banner.
     *
     * @param args Command-line arguments passed to the application.
     */
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(MyApplicationWarDeployment.class);
        Properties props = new Properties();
        
        // Optional: Define any default properties here if needed.
        app.setBannerMode(Mode.CONSOLE); // Show banner in the console
        app.setDefaultProperties(props);
        
        app.run(args);
    }

    /**
     * This method is executed after the Spring application context is initialized.
     * Use it to perform any post-startup logic or initialization.
     *
     * @param args Command-line arguments.
     * @throws Exception if any error occurs during execution.
     */
    @Override
    public void run(String... args) throws Exception {
        // Post-startup logic can go here.
    }
}

/*
================================================================================
📝 Configuration Notes:

This class is intended for use in WAR deployment scenarios. It is only loaded 
when the property `server.app.war.deployment=YES` is explicitly set.

If this property is set to NO or omitted, and no alternative Spring Boot 
application class is available to bootstrap the context (like a CLI-based main 
class), the application will fail with:

❌ Exception:
org.springframework.boot.web.context.MissingWebServerFactoryBeanException:
No qualifying bean of type 'org.springframework.boot.web.servlet.server.ServletWebServerFactory' available

✅ Solution:
- Ensure you have a separate entry point for non-web contexts when needed.
- Or, provide a fallback configuration that disables web server initialization.
================================================================================
*/
```
----

----

```
@OpenAPIDefinition(
    info = @Info(
        title = "My World API",
        version = "1.0",
        description = """
        📘 My World API Documentation.

        <ul>🔐 Note: To access secured endpoints.
        <li> Click here to access <a href="/myworld/public/mylogin.html"> 👉 Login Page</a> 
        on success Redirects to <a href="/myworld/swagger-ui/index.html">🔁 Swagger UI</a>
        <li>To access Swagger UI URLs in doc style of metadata, OpenAPI Specs (YAML/JSON) of all services: 
        <a href="/myworld/v3/api-docs">JSON 🧾 /v3/api-docs</a>, <a href="/myworld/v3/api-docs.yaml">YAML 🧾 /v3/api-docs.yaml</a>
        <li> Access an <a href="/myworld/public/mylogin.html">🌐 Unauthorized resource</a> which redirects to Login Page.
        </ul>
        """
    ),
```


```java
package com.github.yash777.security.crypto;

import java.io.FileNotFoundException;
import java.io.UnsupportedEncodingException;
import java.nio.ByteBuffer;
import java.security.AlgorithmParameters;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.regex.Matcher;
import java.util.regex.Pattern;
import java.security.SecureRandom;

import javax.crypto.BadPaddingException;
import javax.crypto.Cipher;
import javax.crypto.IllegalBlockSizeException;
import javax.crypto.SecretKey;
import javax.crypto.SecretKeyFactory;
import javax.crypto.spec.IvParameterSpec;
import javax.crypto.spec.PBEKeySpec;
import javax.crypto.spec.SecretKeySpec;

import org.apache.commons.codec.binary.Base64;

import lombok.Data;

/**
 * Encryption and Decryption of String data; PBE(Password Based Encryption and Decryption)
 * 
* @author Yash
* https://stackoverflow.com/a/32583766/5081877
* https://stackoverflow.com/questions/992019/java-256-bit-aes-password-based-encryption
*/
//dependency:commons-codec
@SuppressWarnings("resource")
//@Slf4j
@Data 
public class CipherKeyEncryptDecrypt {
	public static void main(String[] args) throws Exception {
		System.out.println("Current JVM version - " + System.getProperty("java.version"));
		
		CipherKeyEncryptDecrypt obj = new CipherKeyEncryptDecrypt();
		
		secretPasswordKey = ENCRYPT_PASS_DB;
		
		String salt_UserName = "admin@dspro.com";
		Date dateFrom = getDateFrom("2023-12-29 10:09:34");
		String raw_Password = "D$Pr^0@dm!n%)";
		String dbEncodeWithDate = "YWRtaW5AZHNwcm8uY29tMjAyMy0xMi0yOVQxMDowOUujxOjQ6K8UZpQ76Mgpd6Y=";
		
		String encoded = obj.encode(raw_Password, salt_UserName, null);
		System.out.println("encode : "+encoded);
		String encodeWithDate = obj.encode(raw_Password, salt_UserName, dateFrom);
		System.out.println("encodeWithDate : "+encodeWithDate);
		String DBDoecodedPassDate = obj.decode(dbEncodeWithDate, salt_UserName, dateFrom);
		System.out.println("DB DoecodedPassDate : "+DBDoecodedPassDate);
		
		obj.checkDefaultFlow();
	}
	private void checkDefaultFlow() throws Exception {
		String creationDate = "2023-12-29 10:09:34"; // yyyy-MM-dd HH:mm:ss
		//String creationDate = "2023-12-29T10:09:34"; // dateFormat = "yyyy-MM-dd'T'HH:mm:ss";
		
		Date dateFrom = getDateFrom(creationDate);
		String salt_UserName = "yash@gmail.com";
		String raw_Password = "Yash@001";
		setSecretPasswordKey();
		for (int i = 0; i < 2; i++) {
			System.err.println("====================================================== Date:"+new Date());
			// Generated Unique String every time - as date is same
			String encodeWithDate = this.encode(raw_Password, salt_UserName, dateFrom);
			System.out.println("encodeWithDate : "+encodeWithDate);
			String doecodedPassDate = this.decode(encodeWithDate, salt_UserName, dateFrom);
			System.out.println("doecodedPassDate : "+doecodedPassDate);
			
			this.matchesDecoded(encodeWithDate, salt_UserName, null, raw_Password);
			this.matchesEncoded(encodeWithDate, salt_UserName, dateFrom, raw_Password);
			
			System.err.println("======================================================");
			
			// Generated non-Unique String every time - as date is same current-timestamp
			String encode = this.encode(raw_Password, salt_UserName, null);
			System.out.println("encode : "+encode);
			String doecodedPass = this.decode(encode, salt_UserName, null);
			System.out.println("doecodedPass : "+doecodedPass);
			
			this.matchesDecoded(encode, salt_UserName, raw_Password);
			this.matchesEncoded(encode, salt_UserName, raw_Password);
		}
	}
	
	// Define characters that will be used to generate the password
	
	static boolean isENCRYPT_PASS_From_File = false;
	// Change this to your desired key
	static String KEY_PATH = "D:/security/SecretPasswordKey.key";
	static String ENCRYPT_PASS_1 = "AW'X;hNxK7^VpogH#tXr(p1hT?!1L;)La.s6tc$T@NO%\"Fh,jN%dey5'PqBz6/9?";
	static String ENCRYPT_PASS_2 = "U,XXx:LO2Lk,^tqA%Ei=#1*Z,FVsEDV68M>>M$A1w3_ST?:|fnDCe&<#q1zvY'&i";
	static String ENCRYPT_PASS_DB = "B&^0QUV^?^SQ.{D|]C[[(+hm'^e7|FJ}Ga-4$T54:(bgpyD,)K{fpE8~M,YMzvu";
	
	static String UTF_8 = "UTF-8";
	static int SALT_SIZE = 24;
	
	static String secretPasswordKey;
	static void setSecretPasswordKey() {
		String generatedPassword = generateRandomPassword(PASSWORD_LENGTH);
		System.out.println("Generated secretKeyPassword: " + generatedPassword);
		ENCRYPT_PASS_1 = generatedPassword;
		
		if (isENCRYPT_PASS_From_File) {
			try {
				secretPasswordKey = new java.util.Scanner(new java.io.File(KEY_PATH)).useDelimiter("\\Z").next();
			} catch (FileNotFoundException e) {
				e.printStackTrace();
			}
		} else {
			secretPasswordKey = ENCRYPT_PASS_1;
		}
		
		System.err.println("Generated Salt Size(16) : " + generateRandomSalt(16));
		System.err.println("Generated Salt Size24(24) : " + generateRandomSalt(24));
		
		System.err.println("Generated Salt Based on User Input (16): " + generateUserSpecificSalt("Yash", 16));
	}
	
	static final String CHARACTERS = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789!@#$%^&*()-_=+[{]}|;:'\",<.>/?";
	static final int PASSWORD_LENGTH = 64; // Length of the generated password
	// Method to generate a random password
	private static String generateRandomPassword(int length) {
		SecureRandom random = new SecureRandom(); // Secure random number generator
		StringBuilder password = new StringBuilder(length);
		
		for (int i = 0; i < length; i++) {
			int randomIndex = random.nextInt(CHARACTERS.length()); // Random index to pick a character
			password.append(CHARACTERS.charAt(randomIndex));
		}
		
		return password.toString(); // Return the generated password as a string
	}
	// Generate a random salt of the required length
	private static String generateRandomSalt(int saltSize) {
		java.security.SecureRandom random = new java.security.SecureRandom();
		byte[] salt = new byte[saltSize]; // Define the required salt size (e.g., 16 or 24 bytes)
		//Salt Size: The length of the salt (in bytes) will be specified by the saltSize parameter.
		// A 16-byte salt will produce a Base64 string of 24 characters.
		// A 24-byte salt will produce a Base64 string of 32 characters.
		random.nextBytes(salt); // Fill the byte array with random values
		//return salt; - byte[]
		String generatedSalt = java.util.Base64.getEncoder().encodeToString(salt);
		System.out.println("Generated Salt as Base64-encoded string: " + generatedSalt);
		return generatedSalt; // Return as Base64 string
	}
	//Generating Salt Based on User Input (e.g., username):
	private static String generateUserSpecificSalt(String userName, int saltSize) {
		//System.currentTimeMillis(): This is used to make the salt unique for each instance, based on the current time (you can use any string that ensures uniqueness).
		String saltBase = userName + System.currentTimeMillis(); // Combine username with a timestamp
		System.out.println("saltBase:"+saltBase);
		
		//Random Bytes: SecureRandom will still generate the cryptographically secure random salt.
		SecureRandom random = new SecureRandom();
		byte[] salt = new byte[saltSize]; // Generate random bytes of the required salt size
		random.nextBytes(salt);
		
		// Combine the base salt with the username-based salt and return the final Base64 encoded salt
		return java.util.Base64.getEncoder().encodeToString(salt);
	}
	
	
	static String dateFormat = "yyyy-MM-dd HH:mm:ss";
	// Convert Date to String
	public static String getStringFrom(Date enrollmentDate) {
		SimpleDateFormat sdf = new SimpleDateFormat(dateFormat);
		String dateAsString = sdf.format(enrollmentDate);
		return dateAsString;
	}
	// Convert String to Date
	public static Date getDateFrom(String creationDate) throws ParseException {
		SimpleDateFormat sdf = new SimpleDateFormat(dateFormat);
		Date date = sdf.parse(creationDate);
		System.out.println("Date :"+date);
		return date;
	}
	
	byte[] saltBytes = new byte[SALT_SIZE];
	
	static int KEY_LENGTH = 128; // 256 // Define key length (256 bits)
	static int ITERATIONS = 1024; // Define number of iterations - 10000
	static String PBKDF2_ALGORITHM = "PBKDF2WithHmacSHA1"; // PBKDF2WithHmacSHA256 - // PBKDF2 with HMAC-SHA256
	// Helper method to generate SecretKey
	private SecretKey generateSecretKey(String salt) throws Exception {
		this.saltBytes = salt.getBytes();
		SecretKeyFactory factory = SecretKeyFactory.getInstance(PBKDF2_ALGORITHM);
		PBEKeySpec spec = new PBEKeySpec(secretPasswordKey.toCharArray(), saltBytes, ITERATIONS, KEY_LENGTH);
		return factory.generateSecret(spec);
	}
	// Helper method to generate IvParameterSpec based on createdDate
	private IvParameterSpec generateIvParameterSpec(Date createdDate) throws UnsupportedEncodingException {
		String ivStrDate = getStringFrom(createdDate);
		System.out.println("IvParameterSpec based on Date :"+ivStrDate);
		
		byte[] ivBytes = new byte[16]; // AES requires 16-byte IV
		byte[] ivSource = ivStrDate.getBytes(UTF_8);
		System.arraycopy(ivSource, 0, ivBytes, 0, Math.min(ivSource.length, ivBytes.length));
		//System.arraycopy(ivStrDate.getBytes(UTF_8), 0, ivBytes, 0, 16);
		IvParameterSpec ivParameterSpec = new IvParameterSpec(ivBytes);
		
		return ivParameterSpec;
	}
	// Extract IV bytes from AlgorithmParameters
	private byte[] getIvBytesFromParams(AlgorithmParameters params) {
		try {
			return params.getParameterSpec(IvParameterSpec.class).getIV();
		} catch (Exception e) {
			return new byte[16]; // Default empty iv if there's an error
		}
	}
	// Helper method to encode result (salt + iv + encrypted data)
	private String encodeResult(byte[] saltBytes, AlgorithmParameters params, byte[] encryptedTextBytes) {
		byte[] ivBytes = getIvBytesFromParams(params);
		// prepend salt and iv
		byte[] buffer = new byte[saltBytes.length + ivBytes.length + encryptedTextBytes.length];
		System.arraycopy(saltBytes, 0, buffer, 0, saltBytes.length);
		System.arraycopy(ivBytes, 0, buffer, saltBytes.length, ivBytes.length);
		System.arraycopy(encryptedTextBytes, 0, buffer, saltBytes.length + ivBytes.length, encryptedTextBytes.length);
		return java.util.Base64.getEncoder().encodeToString(buffer);
	}
	
	static String AES_ALGORITHM = "AES"; // SecretKeySpec - ALOG (AES)
	static String TRANSFORMATION = "AES/CBC/PKCS5Padding"; // Cipher = "AES/CBC/PKCS5Padding"
	public String encode(String rawPass, String salt, Date createdDate) throws Exception {
		SecretKey secretKey = generateSecretKey(salt);
		
		SecretKeySpec secret = new SecretKeySpec(secretKey.getEncoded(), AES_ALGORITHM);
		
		// Encrypt the raw password
		Cipher cipher = Cipher.getInstance(TRANSFORMATION);
		if (createdDate != null) { // AlgorithmParameterSpec
			IvParameterSpec ivParameterSpec = generateIvParameterSpec(createdDate);
			
			cipher.init(Cipher.ENCRYPT_MODE, secret, ivParameterSpec);
		} else {
			cipher.init(Cipher.ENCRYPT_MODE, secret);
		}
		
		AlgorithmParameters params = cipher.getParameters();
		byte[] encryptedTextBytes = cipher.doFinal(rawPass.getBytes(UTF_8));
		
		return encodeResult(saltBytes, params, encryptedTextBytes);
		//return new Base64().encodeToString(buffer);
	}
	
	public String decode(String encryptedText, String salt, Date createdDate) throws Exception {
		SecretKey secretKey = generateSecretKey(salt);
		
		Cipher cipher = Cipher.getInstance(TRANSFORMATION);
		// strip off the salt and iv
		ByteBuffer buffer = ByteBuffer.wrap(new Base64().decode(encryptedText));
		buffer.get(saltBytes, 0, saltBytes.length);
		byte[] ivBytes1 = new byte[cipher.getBlockSize()];
		buffer.get(ivBytes1, 0, ivBytes1.length);
		byte[] encryptedTextBytes = new byte[buffer.capacity() - saltBytes.length - ivBytes1.length];
		buffer.get(encryptedTextBytes);
		// Deriving the key
		SecretKeySpec secret = new SecretKeySpec(secretKey.getEncoded(), AES_ALGORITHM);
		cipher.init(Cipher.DECRYPT_MODE, secret, new IvParameterSpec(ivBytes1));
		byte[] decryptedTextBytes = null;
		try {
			decryptedTextBytes = cipher.doFinal(encryptedTextBytes);
		} catch (IllegalBlockSizeException | BadPaddingException e) {
			System.err.println("Error while decrypt ::"+ e.getMessage());
		}
		return new String(decryptedTextBytes);
	}
	
	public boolean matchesDecoded(String encPass, String salt, String rawPass) throws Exception {
		String decodedPass = decode(encPass, salt, null);
		System.out.println("Fetch DB Password decode and match with raw password - IsMatched:"+decodedPass.equals(rawPass));
		return decodedPass.equals(rawPass);
	}
	public boolean matchesEncoded(String encPass, String salt, String rawPass) throws Exception {
		String reEncodedPassword = encode(rawPass, salt, null);
		System.out.println("Fetch DB Password and match the raw password by decoding it - IsMatched:"+ reEncodedPassword.equals(encPass));
		return reEncodedPassword.equals(encPass); // 
	}
	
	public boolean matchesDecoded(String encPass, String salt, Date createdDate, String rawPass) throws Exception {
		String decodedPass = decode(encPass, salt, null);
		System.out.println("Fetch DB Password decode and match with raw password - IsMatched:"+decodedPass.equals(rawPass));
		return decodedPass.equals(rawPass); // 
	}
	public boolean matchesEncoded(String encPass, String salt, Date createdDate, String rawPass) throws Exception {
		String reEncodedPassword = encode(rawPass, salt, createdDate);
		System.out.println("Fetch DB Password and match the raw password by decoding it - IsMatched:"+reEncodedPassword.equals(encPass));
		return reEncodedPassword.equals(encPass); // 
	}
	
	
	// Common Validations
	static boolean isValidPasswordPattern (String password) {
		String regex = "^(?=.*[0-9])(?=.*[a-z])(?=.*[A-Z])(?=.*[!@#$%&*()-+=^])(?=\\S+$).{8,30}$";
		Pattern pattern = Pattern.compile(regex);
		Matcher matcher = pattern.matcher(password);
		
		return matcher.matches();
	}
}
```
