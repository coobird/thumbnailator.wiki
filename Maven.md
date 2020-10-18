# Using Thumbnailator with Maven

The recommended way to get Thumbnailator is through the Maven Central Repository.

Simply add the following to the `dependencies` section of the `pom.xml`:

```xml
<dependency>
  <groupId>net.coobird</groupId>
  <artifactId>thumbnailator</artifactId>
  <version>[0.4, 0.5)</version>
</dependency>
```

The above dependency definition will fetch the newest available version of Thumbnailator in the 0.4.x version range.

If a specific version of Thumbnailator is required, replace `[0.4, 0.5)` with a specific version number, such as `0.4.3`.


## Snapshot releases

[Snapshot](https://maven.apache.org/guides/getting-started/index.html#What_is_a_SNAPSHOT_version) artifacts can be obtained from the Sonatype's OSSRH by adding the repository shown below.

Note that snapshot releases are not necessarily stable nor free of known bugs, and may not be always available.
**SNAPSHOT versions will be removed once the corresponding release version is available.**

```xml
<repositories>
  <repository>
    <id>ossrh</id>
    <url>https://oss.sonatype.org/content/repositories/snapshots</url>
    <snapshots>
      <enabled>true</enabled>
    </snapshots>
    <releases>
      <enabled>false</enabled>
    </releases>
  </repository>
</repositories>
```