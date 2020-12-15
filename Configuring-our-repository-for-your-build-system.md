## Github Packages

Abort-Mission is distributed using Github Packages for now. Please read
[this page](https://docs.github.com/en/free-pro-team@latest/packages/using-github-packages-with-your-projects-ecosystem)
to see how you need to configure your build ecosystem.

## Bintray - nagyesta

The packages are mirrored to Bintray as well. Please head to [this page](https://bintray.com/beta/#/nagyesta/releases-maven?tab=packages) to see them and find information about the configuration options you have.

Bintray does a great job at showing all the necessary information you would need, but let me show the copy-paste ready personalized configuration here as well.

### Gradle

```groovy
repositories {
    maven {
        name = "BintrayNagyEstaMaven"
        url = uri("https://dl.bintray.com/nagyesta/releases-maven")
    }
}
```

### Maven

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">

    <profiles>
        <profile>
            <id>bintray-nagyesta</id>
            <repositories>
                <repository>
                    <id>bintray-nagyesta-releases-maven</id>
                    <name>bintray-nagyesta</name>
                    <url>https://dl.bintray.com/nagyesta/releases-maven</url>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>bintray-nagyesta-releases-maven</id>
                    <name>bintray-nagyesta-plugins</name>
                    <url>https://dl.bintray.com/nagyesta/releases-maven</url>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>bintray-nagyesta</activeProfile>
    </activeProfiles>
</settings>
```
## Bintray - JCenter

Abort-Mission is published to JCenter as well. The configuration should be pretty much a non-issue as it is easy or already integrated to a wide variety of tools. Please find some example configuration snippets below

### Gradle

```groovy
repositories {
    jcenter()
}
```

### Maven

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<settings xsi:schemaLocation='http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd'
          xmlns='http://maven.apache.org/SETTINGS/1.0.0' xmlns:xsi='http://www.w3.org/2001/XMLSchema-instance'>

    <profiles>
        <profile>
            <id>bintray</id>
            <repositories>
                <repository>
                    <id>central</id>
                    <name>bintray</name>
                    <url>https://jcenter.bintray.com</url>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                </repository>
            </repositories>
            <pluginRepositories>
                <pluginRepository>
                    <id>central</id>
                    <name>bintray-plugins</name>
                    <url>https://jcenter.bintray.com</url>
                    <snapshots>
                        <enabled>false</enabled>
                    </snapshots>
                </pluginRepository>
            </pluginRepositories>
        </profile>
    </profiles>
    <activeProfiles>
        <activeProfile>bintray</activeProfile>
    </activeProfiles>
</settings>
```
