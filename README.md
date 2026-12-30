**This plugin is maintained at [spanishkangaroo/pitest-history2](https://github.com/spanishkangaroo/pitest-history2).**

This repository is the public continuation of [pitest/pitest-history](https://github.com/pitest/pitest-history), originally created by Henry Coles. It remains Apache-2.0 licensed and contributions are welcome.

# Pitest History Plugin

[![Maven Central](https://img.shields.io/maven-central/v/es.cuadril/pitest-history-plugin.svg)](https://central.sonatype.com/artifact/es.cuadril/pitest-history-plugin)

Adds support for basic incremental analysis to Pitest.

See [CHANGELOG.md](CHANGELOG.md) for the release history.

This functionality was originally included in the main pitest codebase, but has been moved to this plugin
for easier maintenance.

## Requirements

* Java 11 or later
* Pitest 1.16.2 or later (see [Compatibility](#compatibility) for the verified versions)

## Usage

Install the plugin as described below. Incremental analysis can then be enabled as described in the 
[Incremental Analysis](https://pitest.org/quickstart/incremental_analysis/) section of the pitest website.

### Maven

```xml
    <plugins>
      <plugin>
        <groupId>org.pitest</groupId>
        <artifactId>pitest-maven</artifactId>
        <version>1.30.2</version>
        <dependencies>
          <dependency>
            <groupId>es.cuadril</groupId>
            <artifactId>pitest-history-plugin</artifactId>
            <version>0.1.0</version>
          </dependency>
        </dependencies>
      </plugin>
   </plugins>
```

## Compatibility

The plugin is compiled against one pitest version and loaded at runtime into whichever version your build uses, so compatibility is verified by running it rather than by reading the version number. `scripts/check-pitest-compatibility.sh` installs the plugin built from this repository and runs a small project twice for each version below; the second run must be fully incremental (no tests executed). The `Pitest compatibility` workflow runs the same script in CI.

| Pitest | Verified |
| --- | --- |
| 1.16.2 | yes |
| 1.23.0 | yes |
| 1.25.9 | yes |
| 1.30.2 | yes |

Versions outside this table are untested rather than known to be broken. To check one, run:

```bash
PITEST_VERSIONS="1.31.0" ./scripts/check-pitest-compatibility.sh
```
