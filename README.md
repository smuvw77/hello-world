# hello-world

A sample multi-module Maven project. The `server` module contains a `Greeter` class, and the `webapp` module packages a JSP application as a WAR file.

## Prerequisites

- JDK 8. The build targets Java 1.6 (`maven-compiler-plugin` in `pom.xml`), which newer JDKs no longer support.
- Apache Maven 3.0.3 or later.
- Docker (optional, only needed to run the app in a container).

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/smuvw77/hello-world.git
   cd hello-world
   ```

2. Build all modules and run the tests:

   ```bash
   mvn clean install
   ```

   This produces `webapp/target/webapp.war`.

## Running the application

### With Jetty

```bash
cd webapp
mvn jetty:run
```

### With Docker

The `Dockerfile` copies `webapp.war` from the repository root into a Tomcat 8 image, so copy the WAR there first:

```bash
cp webapp/target/webapp.war .
docker build -t hello-world .
docker run -p 8080:8080 hello-world
```

Then open <http://localhost:8080/webapp/>.

### With an existing Tomcat

Copy `webapp/target/webapp.war` into Tomcat's `webapps/` directory and start Tomcat.
