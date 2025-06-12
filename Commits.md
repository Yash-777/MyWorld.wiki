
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


```java
/**
 * Demonstrates the difference between ==, equals(), and hashCode() using Strings in Java.
 * Also shows an example of a hash code collision between two distinct strings: "Aa" and "BB".
 *
 * Key Concepts:
 * - `==` checks reference equality (same object in memory)
 * - `equals()` checks logical/content equality
 * - `hashCode()` provides a numeric representation used in hash-based collections like HashMap
 *
 * ⚠️ Even if two strings have the same hash code, they may not be equal.
 *
 * Usage:
 * - Run this class as a Java application to see the behavior printed in the console.
 * 
 * @author 🔐 Yash
 */
public class StringHashCollision {

	public static void main(String[] args) {
		String s1 = "Aa";
		String s2 = "BB";
		
		System.out.println("String s1 = \"Aa\";");
		System.out.println("String s2 = \"BB\";\n");
		
		System.out.println("s1 == s2: " + (s1 == s2));
		System.out.println("s1.equals(s2): " + s1.equals(s2));
		System.out.println("s1.hashCode(): " + s1.hashCode());
		System.out.println("s2.hashCode(): " + s2.hashCode());
		
		System.out.println("\nSummary:");
		if (s1.hashCode() == s2.hashCode()) {
			System.out.println("- Hash codes are equal (collision): " + s1.hashCode());
		}
		if (!s1.equals(s2)) {
			System.out.println("- But strings are not equal: \"" + s1 + "\" != \"" + s2 + "\"");
		}
	}
}
```

```java
package com.github.yash777.file;

import com.github.javaparser.StaticJavaParser;
import com.github.javaparser.ast.CompilationUnit;
import com.github.javaparser.ast.body.*;
import com.github.javaparser.ast.comments.Comment;
import com.github.javaparser.ast.expr.MethodCallExpr;

import java.io.File;
import java.io.IOException;
import java.util.*;

/**
 * Utility class to analyze a Java class file and identify potential refactoring needs based on:
 * <ul>
 *     <li>Class size (line count)</li>
 *     <li>Large methods (more than 50 lines)</li>
 * </ul>
 * 
 * Example Usage:
 * <pre>
 *     JavaClassRefactorAnalyzer.analyze("D:/Yash/FindClass.java");
 * </pre>
 * 
 * Analyzer for Java source files:
 * - Suggests refactorings based on class size and method length
 * - Identifies unused private methods
 * - Includes constructor analysis
 */
public class JavaParserRefactorAnalyzer {

    private static final int MAX_METHOD_LINES = 50;
    private static final int MAX_CLASS_LINES = 300;

    public static void main(String[] args) throws IOException {
    	String workspacePath = "D:\\MySpringMultiModules\\MyWorld\\";
    	String projectSrcPath = "myworld-common\\src\\main\\java\\";
    	String packagePath = "com\\github\\yash777\\security\\crypto\\";
    	String classFileName = "AesCryptoManager.java";

    	String fullFilePath = workspacePath + projectSrcPath + packagePath + classFileName;
    	// String fullFilePath = "D:/Yash/FindClass.java"; // your input file
        analyzeJavaClass(fullFilePath);
    }

    public static void analyzeJavaClass(String filePath) throws IOException {
        CompilationUnit cu = StaticJavaParser.parse(new File(filePath));
        List<MethodCallExpr> methodCalls = cu.findAll(MethodCallExpr.class);
        List<Comment> allComments = cu.getAllContainedComments();

        Set<String> calledMethods = new HashSet<>();
        methodCalls.forEach(call -> calledMethods.add(call.getNameAsString()));

        int totalLines = cu.toString().split("\r?\n").length;
        int commentLines = (int) allComments.stream()
                .map(Comment::getContent)
                .flatMap(content -> content.lines())
                .count();
        int codeOnlyLines = totalLines - commentLines;

        System.out.println("=== Refactoring Suggestions ===");
        System.out.println("Total lines in class: " + totalLines);
        System.out.println("Lines without comments: " + codeOnlyLines);
        if (codeOnlyLines > MAX_CLASS_LINES) {
            System.err.println("⚠️ Class is too large (" + codeOnlyLines + " lines). Consider splitting it.");
        }

        System.out.println("\n=== TypeDeclaration Analysis ===");
        List<TypeDeclaration<?>> types = cu.getTypes();
        for (TypeDeclaration<?> type : types) {
            analyzeType(type, methodCalls);
        }
    }
    
    private static void analyzeType(TypeDeclaration<?> type, List<MethodCallExpr> methodCalls) {
    	boolean includingModifiers = true, includingThrows = true, includingParameterName = true;
    	
    	Set<String> calledMethods = new HashSet<>();
        methodCalls.forEach(call -> calledMethods.add(call.getNameAsString()));

        // Analyze constructors - List<ConstructorDeclaration> constructors = cu.findAll(ConstructorDeclaration.class);
        System.out.println("\n=== Constructor Analysis ===");
        for (ConstructorDeclaration constructor : type.getConstructors()) {
            int len = constructor.getEnd().get().line - constructor.getBegin().get().line + 1;
            String sig = constructor.getDeclarationAsString(includingModifiers, includingThrows, includingParameterName);
            System.out.printf("✅ Constructor '%s' is %d %s. No action needed.%n", sig, len, lineWord(len));
        }

        // Analyze methods - List<MethodDeclaration> methods = cu.findAll(MethodDeclaration.class);
        for (MethodDeclaration method : type.getMethods()) {
            int len = method.getEnd().get().line - method.getBegin().get().line + 1;
            String sig = method.getDeclarationAsString(includingModifiers, includingThrows, includingParameterName);
            if (len > MAX_METHOD_LINES) {
                System.err.printf("🔧 Method '%s' is too long (%d %s). Consider refactoring.%n", sig, len, lineWord(len));
            } else {
                System.out.printf("✅ Method '%s' is %d %s. No action needed.%n", sig, len, lineWord(len));
            }
            
            boolean isPrivate = method.isPrivate();
            boolean isUsed = calledMethods.contains(method.getNameAsString());

            if (isPrivate && !isUsed) {
                System.err.println("🗑️ Private method '" + sig + "' appears unused. Consider removing.");
            }
        }
        
     // Analyze Inner Members: Enums and Inner Classes
        if (!type.getMembers().isEmpty()) {
            for (BodyDeclaration<?> member : type.getMembers()) {

                // Analyze inner enums
                if (member instanceof EnumDeclaration) {
                    EnumDeclaration enumDecl = (EnumDeclaration) member;
                    System.out.println("\n=== Enum Declarations ===");
                    System.out.println("🟦 Enum: " + enumDecl.getName());
                    for (ConstructorDeclaration constructor : enumDecl.getConstructors()) {
                        int len = constructor.getEnd().get().line - constructor.getBegin().get().line + 1;
                        String sig = constructor.getDeclarationAsString(includingModifiers, includingThrows, includingParameterName);
                        System.out.printf("  ✅ Enum Constructor '%s' is %d %s. No action needed.%n", sig, len, lineWord(len));
                    }
                }

                // Analyze inner classes
                if (member instanceof ClassOrInterfaceDeclaration) {
                    ClassOrInterfaceDeclaration innerClass = (ClassOrInterfaceDeclaration) member;
                    System.out.println("\n=== Inner Class Declarations ===");
                    System.out.println("📦 Inner Class: " + innerClass.getName());

                    // Constructors
                    for (ConstructorDeclaration constructor : innerClass.getConstructors()) {
                        int len = constructor.getEnd().get().line - constructor.getBegin().get().line + 1;
                        String sig = constructor.getDeclarationAsString(includingModifiers, includingThrows, includingParameterName);
                        System.out.printf("  ✅ Constructor '%s' is %d %s. No action needed.%n", sig, len, lineWord(len));
                    }

                    // Methods
                    for (MethodDeclaration method : innerClass.getMethods()) {
                        int len = method.getEnd().get().line - method.getBegin().get().line + 1;
                        String sig = method.getDeclarationAsString(includingModifiers, includingThrows, includingParameterName);
                        if (len > MAX_METHOD_LINES) {
                            System.err.printf("  ❗ Method '%s' is too long (%d %s). Consider refactoring.%n", sig, len, lineWord(len));
                        } else {
                            System.out.printf("  ✅ Method '%s' is %d %s. No action needed.%n", sig, len, lineWord(len));
                        }
                    }
                }
            }
        }
    }

    private static String lineWord(int lines) {
        return lines == 1 ? "line" : "lines";
    }
}
```

```java
package com.github.yash777.file;

import java.io.BufferedInputStream;
import java.io.BufferedWriter;
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.FileWriter;
import java.io.IOException;
import java.text.SimpleDateFormat;
import java.util.Date;

/**
 * Utility class for file operations such as generating large files and splitting them into smaller chunks.
 */
public class LargeFileSplitterUtility {
	
	public static void main(String[] args) {
		String dir = "D:\\ProjectSetup\\";
		String inputFile = dir + "application.log"; // Input file path
		String outputDir = dir + "split_parts"; // Output directory - More readable and consistent
		
		// Uncomment to generate a 10MB dummy file
		createDummyFile(inputFile, 10);
		
		// Split the file into 2MB chunks (can be changed via parameter)
		splitFile(inputFile, outputDir, 2);
	}
	
	/**
	 * Creates a dummy file with the specified size in MB, filled with repeated lines of text.
	 *
	 * @param filePath Path to the file to create.
	 * @param sizeMB   Desired size of the file in megabytes.
	 */
	public static void createDummyFile(String filePath, int sizeMB) {
		File file = new File(filePath);
		long targetSize = sizeMB * 1024L * 1024L; // Convert MB to bytes
		long currentSize = 0;
		
		SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss,SSS");
		long currentTime = System.currentTimeMillis();
		
		try (BufferedWriter writer = new BufferedWriter(new FileWriter(file))) {
			while (currentSize < targetSize) {
				String timestamp = sdf.format(new Date(currentTime));
				String line = timestamp + " INFO  This is a dummy log line for testing purposes.\n";
				writer.write(line);
				currentSize += line.getBytes().length;
				currentTime += 1000; // increment by 1 second
				
				writer.write(line);
				currentSize += line.getBytes().length;
			}
			System.out.println("Dummy file created with size: " + sizeMB + "MB");
		} catch (IOException e) {
			System.err.println("Error while creating dummy file: " + e.getMessage());
		}
	}
	
	/**
	 * Splits the specified input file into smaller files of the given chunk size.
	 *
	 * @param inputFilePath Path to the file to be split.
	 * @param outputDirPath Directory where split files will be saved.
	 * @param chunkSizeMB   Size of each chunk in megabytes.
	 */
	public static void splitFile(String inputFilePath, String outputDirPath, int chunkSizeMB) {
		File inputFile = new File(inputFilePath);
		long chunkSize = chunkSizeMB * 1024L * 1024L; // Convert MB to bytes
		String baseName = inputFile.getName().replaceFirst("[.][^.]+$", ""); // Remove file extension
		
		File outputDirectory = new File(outputDirPath);
		if (!outputDirectory.exists()) {
			outputDirectory.mkdir();
		}
		
		try (BufferedInputStream bis = new BufferedInputStream(new FileInputStream(inputFile))) {
			byte[] buffer = new byte[1024 * 1024]; // 1 MB buffer
			int bytesRead;
			long bytesWritten = 0;
			int partCounter = 1;
			
			FileOutputStream fos = new FileOutputStream(new File(outputDirectory,
					baseName + "_part_" + partCounter + ".txt"));
			
			while ((bytesRead = bis.read(buffer)) != -1) {
				if (bytesWritten + bytesRead > chunkSize) {
					fos.close();
					partCounter++;
					fos = new FileOutputStream(new File(outputDirectory,
							baseName + "_part_" + partCounter + ".txt"));
					bytesWritten = 0;
				}
				fos.write(buffer, 0, bytesRead);
				bytesWritten += bytesRead;
			}
			
			fos.close();
			System.out.println("File split successfully into " + partCounter + " parts.");
		} catch (IOException e) {
			System.err.println("Error while splitting the file: " + e.getMessage());
		}
	}
}
```

```java
package com.github.yash777.file;

import java.io.File;
import java.util.ArrayList;
import java.util.List;

/**
 * ModularStructurePrinterPomTree is a utility program that prints a tree-structured view
 * of a multi-module Maven project directory, displaying only folders
 * that contain a {@code pom.xml} file or have subfolders that do.
 * 
 * <p>It skips Maven build output folders such as {@code target} and
 * compiled class folders like {@code bin}.
 *
 * <h2>Example Directory:</h2>
 * <pre>
 * D:\MySpringMultiModules\MyWorld
 * ├── myworld-api
 * │   └── pom.xml
 * ├── myworld-db
 * │   └── pom.xml
 * ├── myworld-common
 * │   └── pom.xml
 * ├── target  (skipped)
 * └── bin	 (skipped)
 * </pre>
 *
 * <h2>Sample Output:</h2>
 * <pre>
 * 📦 MyWorld
 * ├── 📦 myworld-api
 * ├── 📦 myworld-db
 * └── 📦 myworld-common
 * </pre>
 *
 * @author Yashwanth
 */
public class ModularStructurePrinterPomTree {

	/**
	 * Entry point of the application. This method determines the root path for the modular Maven project:
	 * <ul>
	 *   <li>If a command-line argument is provided, it uses that as the project root path.</li>
	 *   <li>If no argument is provided, it falls back to a hardcoded default path.</li>
	 * </ul>
	 * Then it recursively prints a tree structure of folders that contain {@code pom.xml} files,
	 * excluding Maven build folders like {@code target} and {@code bin}.
	 *
	 * @param args Optional. The first argument can be the root directory path for the multi-module project.
	 *             If omitted, the default path {@code D:\MySpringMultiModules\MyWorld} is used.
	 */
	public static void main(String[] args) {
		String rootPath;
		if (args.length == 0) {
			// Hardcoded path to the root directory of the multi-module project
			//rootPath = "D:\\MySpringMultiModules\\MyWorld";
			rootPath = "D:\\Vorwork_DSPRO\\VCE-25474\\code_VCE_25474";
		} else {
			rootPath = args[0];
		}
		File rootDir = new File(rootPath);

		if (!rootDir.exists() || !rootDir.isDirectory()) {
			System.out.println("Invalid directory: " + rootPath);
			return;
		}

		System.out.println("Maven Modules Containing pom.xml: \n📦 " + rootDir.getName());
		printPomTree(rootDir, "", true);
	}

	/**
	 * Recursively prints a directory tree structure starting from the given folder.
	 * Only includes folders that contain a {@code pom.xml} or have descendants that do.
	 * Skips folders named {@code target} or {@code bin}.
	 *
	 * @param dir	The current directory to process
	 * @param prefix Prefix for formatting the output tree structure
	 * @param isLast True if this is the last item in the current directory
	 */
	private static void printPomTree(File dir, String prefix, boolean isLast) {
		File[] children = dir.listFiles(File::isDirectory);
		if (children == null || children.length == 0) return;

		List<File> pomFolders = new ArrayList<>();
		for (File child : children) {
			String folderName = child.getName();
			if (folderName.equalsIgnoreCase("target") || folderName.equalsIgnoreCase("bin")) {
				continue; // Skip build output folders
			}

			if (containsPom(child)) {
				pomFolders.add(child);
			} else if (hasPomDescendant(child)) {
				pomFolders.add(child);
			}
		}

		for (int i = 0; i < pomFolders.size(); i++) {
			File child = pomFolders.get(i);
			boolean last = (i == pomFolders.size() - 1);

			System.out.println(prefix + (last ? "└── " : "├── ") + "📦 " + child.getName());

			printPomTree(child, prefix + (last ? "	" : "│   "), last);
		}
	}

	/**
	 * Checks if the specified folder contains a {@code pom.xml} file.
	 *
	 * @param folder The directory to check
	 * @return true if the folder contains {@code pom.xml}, false otherwise
	 */
	private static boolean containsPom(File folder) {
		return new File(folder, "pom.xml").exists();
	}

	/**
	 * Recursively checks whether any child directory (excluding {@code target} and {@code bin})
	 * contains a {@code pom.xml}.
	 *
	 * @param folder The root folder to start checking from
	 * @return true if a descendant contains {@code pom.xml}, false otherwise
	 */
	private static boolean hasPomDescendant(File folder) {
		String folderName = folder.getName();
		if (folderName.equalsIgnoreCase("target") || folderName.equalsIgnoreCase("bin")) {
			return false;
		}

		File[] files = folder.listFiles();
		if (files == null) return false;

		for (File file : files) {
			if (file.isDirectory()) {
				if (containsPom(file) || hasPomDescendant(file)) {
					return true;
				}
			}
		}
		return false;
	}
}
```

