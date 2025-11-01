# Multi-stage Dockerfile for Gradle
# Stage 1: Build stage
FROM gradle:8-jdk21 AS builder

# Set working directory
WORKDIR /app

# Copy gradle wrapper
COPY gradlew .
COPY gradle ./gradle

# Copy build files
COPY build.gradle .
COPY settings.gradle .

# Copy gradle.properties if it exists
COPY gradle.properties* ./

# Copy source code
COPY src ./src

# Make gradlew executable and build
RUN chmod +x gradlew
RUN ./gradlew clean build -x test --no-daemon

# Stage 2: Runtime stage
FROM eclipse-temurin:21-jre

# Set working directory
WORKDIR /app

# Copy the JAR from build stage
COPY --from=builder /app/build/libs/*.jar app.jar

# Expose port
EXPOSE 8080

# Set JVM options
ENV JAVA_OPTS="-Xms512m -Xmx1024m -XX:+UseG1GC"

# Run the application
ENTRYPOINT ["sh", "-c", "java $JAVA_OPTS -jar app.jar"]