# Java 27 is the version in pom.xml. This stage exists only to compile:
# it has a JDK and Maven, and nothing from it is kept except the JAR.
FROM maven:3.10-eclipse-temurin-27 AS build

# Later commands run in /app, so the copy paths below stay short.
WORKDIR /app

# The POM is copied on its own so Docker can cache the dependency layer.
# That layer is reused until pom.xml itself changes.
COPY pom.xml .

# Resolve dependencies before any Java source is present. Editing a class
# then does not download the same libraries again.
RUN mvn -B -q dependency:go-offline

# Source is a separate layer, copied only after the dependencies exist.
COPY src ./src

# Build the runnable JAR. Tests are not repeated here; CI already runs them.
# -B keeps the Maven log plain so a failure is easy to read.
RUN mvn -B -q clean package -DskipTests

# The image that actually runs needs a JRE, not a compiler or Maven.
# Alpine keeps that runtime image small.
FROM eclipse-temurin:27-jre-alpine

WORKDIR /app

# The process must not be root. A fixed uid lets a host check that later.
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app

# Uploads go to /data/avatars. It has to exist and belong to the app user,
# including when a named volume is first created from this directory.
RUN mkdir -p /data/avatars && chown app:app /data/avatars

# The JAR stays owned by root. The app user can read it and cannot change it.
COPY --from=build /app/target/avatar-service.jar app.jar

# Every process from here, including Java, runs as the app user.
USER 10001:10001

# The service listens on 8090. This records that; it does not publish the port.
EXPOSE 8090

# Exec form, so Docker signals the JVM directly and no shell sits in between.
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
