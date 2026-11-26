# Red Hat build of HawtIO Examples

<!--
[![Build](https://github.com/jboss-fuse/hawtio-examples/actions/workflows/build.yml/badge.svg?branch=rhbac-4.14)](https://github.com/jboss-fuse/hawtio-examples/actions/workflows/build.yml)
-->

This repository is a collection of runnable example applications for the Red Hat build of HawtIO.
Each example shows how to embed, secure, extend, or connect to the HawtIO console on a specific runtime.
Use these examples as a starting point for your own applications and as a reference for configuration.

## Branches and versions

Each branch of this repository targets one release stream of the Red Hat build of Apache Camel (`rhbac-<version>`).
Check out the branch that matches the product version you use, because dependency versions and example code differ between branches.

The `rhbac-4.22` branch is built against the following versions:

| Component | Version |
|-----------|---------|
| Red Hat build of HawtIO | `4.5.0.redhat-00005` |
| Camel Quarkus platform BOM | `3.40.1.redhat-00004` |
| Camel Spring Boot BOM | `4.22.1.redhat-00016` |
| Spring Boot | `4.1.2` |
| Jolokia integration | `0.9.0.redhat-00001` |

The authoritative values are the properties in [`pom.xml`](pom.xml).
For the Camel Quarkus platform BOM and Camel Spring Boot BOM versions released by Red Hat, see the [Red Hat build of Apache Camel Release Schedule](https://access.redhat.com/articles/7021827).

## Prerequisites

- Java 17 or later. The examples are compiled for Java 17 and built in CI with Java 17 and 21.
- Apache Maven.
- Access to the Red Hat Maven repositories. The GA and early-access repositories are declared in [`pom.xml`](pom.xml).
- A container engine such as Podman or Docker. It is required only by the Keycloak examples, and optionally for building container images.
- [Camel JBang](https://camel.apache.org/manual/camel-jbang.html). It is required only by the [Camel JBang](camel-jbang/) example.

Node.js and Yarn are not required. The plugin examples download them through the `frontend-maven-plugin`.

## Examples

The following table lists all examples. See [Choosing an example](#choosing-an-example) to find the right one for your use case.


| Example | Description |
|---------|-------------|
| [Camel JBang](camel-jbang/) | This example demonstrates how you can use Hawtio with Camel JBang. |
| [Keycloak integration](keycloak-integration/) | An example set of Keycloak realm and Hawtio Keycloak configuration files. |
| [Quarkus](quarkus/) | This sample application shows how to run Hawtio with Quarkus. |
| [Quarkus with Keycloak](quarkus-keycloak/) | This sample application shows how to run Hawtio with Quarkus and Keycloak authentication. |
| [Quarkus with Camel Observability](quarkus-observability/) | This sample application shows how to run Hawtio with Quarkus and Camel Observability. |
| [Sample plugin](sample-plugin/) | A sample Hawtio plugin project written in TypeScript. This project doesn't run standalone, but is supposed to be used with other Spring Boot, Quarkus, or WAR projects. |
| [Spring Boot](springboot/) | This sample application shows how to run Hawtio with Spring Boot 4. |
| [Spring Boot with authentication](springboot-authentication/) | Sample application for Hawtio + Spring Boot 4 with authentication enabled. |
| [Spring Boot with Keycloak](springboot-keycloak/) | Sample application for Hawtio + Spring Boot 4 with authentication enabled through Keycloak integration. |
| [Spring Boot with Log4J2](springboot-log4j2/) | This sample application shows how to run Hawtio with Spring Boot 4 and Log4J2. |
| [Spring Boot with Camel Observability](springboot-observability/) | This sample application shows how to run Hawtio with Spring Boot 4 and Camel Observability. |
| [Spring Boot with OpenID Connect](springboot-oidc/) | This sample application shows how to run Hawtio with Spring Boot 4 and OpenID Connect authentication delegated to Keycloak. |
| [Spring Boot with plugin](springboot-plugin/) | This sample application demonstrates how to write and use a custom plugin with Spring Boot 4. |
| [Spring Boot with Spring Security](springboot-security/) | This sample application shows how to run Hawtio with Spring Boot 4 and Spring Security. |
| [Sample plugin in WAR](war-plugin/) | This sample application demonstrates how to write a plugin for Hawtio as a WAR file. |

## Choosing an example

Start with the plain example for your runtime, then move to the example that adds the feature you need.

- I want to run HawtIO on **Spring Boot**: start with [Spring Boot](springboot/).
- I want to run HawtIO on **Quarkus**: start with [Quarkus](quarkus/).
- I want to **attach HawtIO to an existing Camel application** without changing it: try [Camel JBang](camel-jbang/).
- I want to **secure HawtIO** with a username and password: see [Spring Boot with authentication](springboot-authentication/) or [Spring Boot with Spring Security](springboot-security/).
- I want to **sign in through Keycloak or OpenID Connect**: see [Spring Boot with OpenID Connect](springboot-oidc/), [Spring Boot with Keycloak](springboot-keycloak/), or [Quarkus with Keycloak](quarkus-keycloak/). All of them use the shared assets in [Keycloak integration](keycloak-integration/).
- I want to **write my own HawtIO plugin**: see [Sample plugin](sample-plugin/), then [Spring Boot with plugin](springboot-plugin/) or [Sample plugin in WAR](war-plugin/).
- I want to **monitor Camel health and metrics**: see [Spring Boot with Camel Observability](springboot-observability/) or [Quarkus with Camel Observability](quarkus-observability/).
- I want to use **Log4J2** as the logging framework: see [Spring Boot with Log4J2](springboot-log4j2/).

## Getting started

Clone the repository and check out the branch that matches your product version:

```console
git clone https://github.com/jboss-fuse/hawtio-examples.git
cd hawtio-examples
git checkout rhbac-4.22
```

Build all examples from the repository root:

```console
mvn install
```

To skip the tests and the front-end build of the plugin projects, use the `fastinstall` profile:

```console
mvn install -Pfastinstall
```

You can also build and run a single example. Change to its directory and follow the instructions in its `README.md`:

```console
cd springboot
mvn spring-boot:run
```

Then open HawtIO in your browser. The default URLs are listed below. Each example's `README.md` gives the exact URL and credentials.

- Spring Boot examples: <http://localhost:10001/actuator/hawtio/> (the application itself runs on port 10000)
- Quarkus examples: <http://localhost:8080/hawtio> (the default credentials are `hawtio` / `hawtio`)
- WAR plugin example: <http://localhost:8080/hawtio> (run with `mvn jetty:run`)

### Running the Keycloak examples

[Spring Boot with OpenID Connect](springboot-oidc/), [Spring Boot with Keycloak](springboot-keycloak/), and [Quarkus with Keycloak](quarkus-keycloak/) need a running Keycloak server with the `hawtio-demo` realm.
You can start one with the helper script in [Keycloak integration](keycloak-integration/):

```console
cd keycloak-integration
./run-keycloak.sh
```

The Keycloak admin console is then available at <http://localhost:18080/admin/>. The administrator credentials are `admin` / `admin`.
Each example's `README.md` describes the predefined users and roles.

## Troubleshooting

- **Dependencies cannot be resolved.** Make sure that your Maven settings do not mirror all repositories to a repository that does not contain the Red Hat artifacts. The Red Hat GA and early-access repositories declared in [`pom.xml`](pom.xml) must be reachable.
- **Port already in use.** The Spring Boot examples use ports 10000 and 10001, Quarkus and the WAR plugin example use 8080, and Keycloak uses 18080. Stop other applications that use these ports, or change the port in the example's configuration.
- **The Java version is too old.** Run `mvn -version` and confirm that Maven runs on Java 17 or later.
- **A plugin example fails to build.** The plugin examples build the TypeScript project with Node.js and Yarn that Maven downloads through the `frontend-maven-plugin`. Check that the build machine can reach the npm registry.

## Documentation and support

- [Red Hat build of Apache Camel 4.22 documentation](https://docs.redhat.com/en/documentation/red_hat_build_of_apache_camel/4.22)
- [Red Hat build of Apache Camel Release Schedule](https://access.redhat.com/articles/7021827)
- [Red Hat Customer Portal](https://access.redhat.com/) for product documentation and support
- [Upstream Hawtio project](https://hawt.io/)

These examples demonstrate features and configuration. Review and harden them (for example credentials, roles, and network exposure) before you use any part of them in production.

## License

This project is licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
