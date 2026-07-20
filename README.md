# Maven Laboratory Practical - Part 01



- Studnet Name: D.M.S.T.Bandara
- Registration Number: 245009P
- **Group:** com.mycompany
- **Module:** Software Engineering

## Task Summary

### Task 1 – Maven Hello World Project

- Created a Java project using Apache Maven.
- Implemented a simple "Hello World" application in `App.java`.
- Built the project using the Maven build lifecycle.
- Verified successful compilation, testing, and packaging using Maven commands.
- Generated the executable JAR file in the `target` directory.

## Build Instructions

Compile the project:

```bash
mvn compile
```

Run the application:

```bash
mvn exec:java -Dexec.mainClass="com.mycompany.app.App"
```

Run tests:

```bash
mvn test
```

Package the project:

```bash
mvn package
```
