## Home: Aalto XML processor

Aalto XML processor is an ultra-high performance Stax XML processor (parser, generator) implementation. It also implements SAX2 API, as well as [Stax2 extension](https://github.com/FasterXML/stax2-api) to core Stax API.

## Licensing

Aalto is licensed under Apache License 2.0 (https://www.apache.org/licenses/LICENSE-2.0.txt).

## Releases

Aalto follows [Apache versioning](https://apr.apache.org/versioning.html) convention, and similar to [Semantic Versioning](https://semver.org) from external user perspective.

### 1.4.0

Released on May 19, 2026.

* [#5](../issues/5): Complete validation implementation of `XMLStreamWriter`
* [#56](../issues/56): Aalto writes too many default namespace `xmlns` attributes if `IS_REPAIRING_NAMESPACES` enabled
* [#66](../issues/66): `XMLReaderImpl.getAttributeValue(String, String)` does not ignore namespace if `null` (should as per Stax API)
* [#73](../issues/73): `getLocation()` character offset doesn't count xml prolog for non-utf8 documents
* [#79](../issues/79): DTD RootName only returned correctly if it consists of a multiple of 4 bytes
* [#80](../issues/80): SAX `Attributes.getValue(String qName)` sometimes returns values from previous elements
* [#97](../issues/97): `NsBinding#createDefaultNs` uses `null` instead of `XMLConstants.DEFAULT_NS_PREFIX`
* [#100](../issues/100): Character sequence "]]" is not fully written inside CDATA section: one "]" is discarded
* [#105](../issues/105): Change JDK baseline to Java 8 (from 1.6)
* [#116](../issues/116): Convert tests from JUnit 4 to JUnit 5
* [#129](../issues/129): Buffer boundary failure when writing "split" CDATA end marker (`]]>`)
* Fix `Utf32Reader` constructor: previously failed to assign input stream, buffer and pointer fields, so UTF-32 documents always parsed as empty.
* Update `oss-parent` dep to v79
* Update `stax2-api` dep to 4.3.0 (from 4.2.2)

### 1.3.4

Released on September 26, 2025.

Only changes were to publishing (via Sonatype Central) and Maven build; no functional changes

### 1.3.3

Released on June 7, 2024. Fixes included:

* [#86](../issues/86): Multi-byte characters are split in `writeCData()` if first byte sits right at the end of the buffer
* [#90](../issues/90): Update stax2-api dep to 4.2.2 (from 4.2)
* [#91](../issues/91): Multi-byte characters are split in `writeComment()` if first byte sits right at the end of the buffer
* [#93](../issues/93): Multi-byte characters are split in `writePI()` if first byte sits right at the end of the buffer

### 1.3.2

Released on April 25, 2022. Fixes included:

* [#78](../issues/78): Async parsing turns &quot; inside element content into apostrophe

### 1.3.1

Released on January 14, 2022. Fixes included:

* [#75](../issues/75): Fixing a bug when multi-byte characters were split

### 1.3.0

Released on May 11, 2021. Fixes included:

* [#65](../issues/65): Support disabling General Entity Reference replacement in attribute values (using new `AaltoInputProperties.P_RETAIN_ATTRIBUTE_GENERAL_ENTITIES` property for SAX and Stax)
* Fix minor offset check bug in `AsyncByteArrayScanner`/`AsyncByteBufferScanner`

## Documentation

### Usage

* [Async parsing](./Code-sample:-Async-parsing)

### Javadocs

* [1.3](http://FasterXML.github.io/aalto-xml/javadoc/1.3/)
* [1.2](http://FasterXML.github.io/aalto-xml/javadoc/1.2/)
* [1.1](http://FasterXML.github.io/aalto-xml/javadoc/1.1/)
* [1.0](http://FasterXML.github.io/aalto-xml/javadoc/1.0/)

## Artifacts

Most commonly artifacts are accessed using Maven, via Maven 2 repositories:

* groupId: `com.fasterxml`
* artifactId: `aalto-xml`

New releases are done using [[Sonatype Maven repository | http://oss.sonatype.org/index.html]],from which they are automatically copied (with an hour of delay) to the [[Central Maven repository | http://repo1.maven.org/]].
Here are quick links to the central Maven repository for manual downloading:

* 1.3.4: [jar](http://repo2.maven.org/maven2/com/fasterxml/aalto-xml/1.3.4/aalto-xml-1.3.4.jar) (released 26-Sep-2025)
* 1.2.2: [jar](http://repo2.maven.org/maven2/com/fasterxml/aalto-xml/1.2.2/aalto-xml-1.2.2.jar) (released 14-Sep-2019) -- With JDK9+ `module-info`; `BufferRecycler` fix
* 1.1.1: [jar](http://repo2.maven.org/maven2/com/fasterxml/aalto-xml/1.1.1/aalto-xml-1.1.1.jar) (released 18-Sep-2018)
* 1.0.0: [jar](http://repo2.maven.org/maven2/com/fasterxml/aalto-xml/1.0.0/aalto-xml-1.0.0.jar) (released 23-Nov-2015)
