# Steps to resolve Oracle Dependency error in Maven Project
---
* When we add oracle dependency to pom.xml, gives a error: Unknown artifact id or unable to resolve it.   
    `<dependency>`  
    `<groupId>com.oracle</groupId>`  
    `<artifactId>ojdbc6</artifactId>`  
    `<version>11.2.0</version>`  
    `</dependency>`
* To solve this issue, add `JAVA_HOME=C:\Program Files\Java\jdk1.7.0_67` in the system variables (change it as per your java version)
* Add `M2_HOME=E:\DevOps TTT\Softwares\apache-maven-3.3.9-bin\apache-maven-3.3.9` in the system variables
* Add both JAVA_HOME and M2_HOME variables in the PATH system variable as `%JAVA_HOME%\bin;%M2_HOME%\bin`.
* In command prompt, write down
   `mvn install:install-file -Dfile=E:\SOFTWARES\ojdbc6.jar -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=11.2.0 -Dpackaging=jar`


               