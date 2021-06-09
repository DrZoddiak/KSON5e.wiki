# How to use this project

First ensure you have imported the project

### Gradle
```
allprojects {
	repositories {
		...
	        maven { url 'https://jitpack.io' }
	}
}
```
```
dependencies {
        implementation 'com.github.DrZoddiak:KSON5e:{Version}'
}
```

### Maven
```
<repositories>
	<repository>
		<id>jitpack.io</id>
		<url>https://jitpack.io</url>
	</repository>
</repositories>
```
```
<dependency>
	<groupId>com.github.DrZoddiak</groupId>
	<artifactId>KSON5e</artifactId>
	<version>{Version}</version>
</dependency>
```