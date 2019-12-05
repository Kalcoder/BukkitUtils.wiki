# Installation

To install BukkitUtils, you need to import the dependency using Gradle or Maven, or you can use a JAR as an external library.

### Gradle

To import the Gradle dependency, follow these steps.

1. Follow the guide [here](https://help.github.com/en/github/managing-packages-with-github-packages/configuring-gradle-for-use-with-github-packages#authenticating-to-github-packages) to authenticate to GitHub Packages.
2. Add this to your _build.gradle_ replacing **VERSION** with the version you want to use:

```groovy
dependencies {
    implementation 'com.github.Kalcoder:BukkitUtils:VERSION'
}
```

3. Go into your terminal and type `gradle install` to install the dependency

### Maven

To import the Maven dependency, follow these steps.

1. Follow the guide [here](https://help.github.com/en/github/managing-packages-with-github-packages/configuring-apache-maven-for-use-with-github-packages#authenticating-to-github-packages) to authenticate to GitHub Packages.
2. Add this to your _pom.xml_ replacing **VERSION** with the version you want to use:

```xml
<dependency>
  <groupId>com.github.Kalcoder</groupId>
  <artifactId>BukkitUtils</artifactId>
  <version>1.1.1</version>
</dependency>
```

3. Go into your terminal and type `mvn install` to install the dependency

### JAR (External Library) - IntelliJ

To use the JAR file as an external library, follow these steps

1. If you haven't already, create a Java project in IntelliJ
2. Go to the releases tab of this repository and download the version of BukkitUtils that you want to use.
3. Create a folder called `libs` in the root your project if there isn't one already.
4. Click on Project Structure (Ctrl+Alt+Shift+S) in the top right
5. Select your module in Modules and go to the Dependencies tab
6. Click Add (Alt+Insert) -> JARs or Directories... and select your `libs` directory that you created.
7. Click OK to save changes

[Next](https://github.com/Kalcoder/BukkitUtils/wiki/Creating-a-Command)
