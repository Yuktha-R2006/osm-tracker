# Stage 1: Build the Spring Boot application
FROM maven:3.9.9-eclipse-temurin-17 AS build

WORKDIR /app

# Copy Maven descriptor and source code
COPY pom.xml .
COPY src ./src

# Package the executable JAR (skipping tests)
RUN mvn clean package -DskipTests

# Stage 2: Lightweight Java 17 JRE runtime
FROM eclipse-temurin:17-jre-alpine

WORKDIR /app

# Copy the generated JAR from the build stage
COPY --from=build /app/target/backend-1.0.0.jar app.jar

# Copy existing platform logo uploads into the runtime image
COPY public/uploads ./public/uploads

# Default port (Render injects the PORT environment variable at runtime)
EXPOSE 8080

# Use Render's dynamic PORT environment variable, defaulting to 8080
ENTRYPOINT ["sh", "-c", "exec java -Dserver.port=${PORT:-8080} -jar app.jar"]
