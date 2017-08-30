You can use **[JitPack](https://jitpack.io/)** to easily use the releases here on GitHub! JitPack requires no installation, just add it as a repoistory! 

We have instructions for:
* [Gradle](#gradle)
* [Maven](#maven)


## Gradle
Gradle is recommended for it's easy-to-use syntax! 

Add the jitpack.io repository:

```gradle
allprojects {
	repositories {
		// .. along with your other repositories 
		maven { url "https://jitpack.io" }
	}
}
```

Now depend on LegacyFactions:

```gradle
dependencies {
	// ... use compileOnly like you would with spigot-api! 
	compileOnly group: "org.spigotmc", name: "spigot-api", version: "1.11-R0.1-SNAPSHOT";	
	compileOnly group: "com.github.redstone", name:"LegacyFactions", version: "v1.4.3" 
}

```

## Maven
Maven is another popular build tool that uses XML.

Add the jitpack.io repository:
```xml
<repositories>
	<!-- along with your other repositories -->
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```

Now depend on LegacyFactions:

```xml
<dependency>
	<groupId>com.github.redstone</groupId>
	<artifactId>LegacyFactions</artifactId>
	<version>v1.4.3</version>
</dependency>
```
