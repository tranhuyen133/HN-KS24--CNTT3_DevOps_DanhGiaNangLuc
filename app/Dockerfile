# ---- Giai đoạn build: có Gradle + JDK 17 ----
FROM gradle:8.10.2-jdk17 AS build
WORKDIR /src
COPY . .
RUN chmod +x gradlew && ./gradlew bootJar --no-daemon -x test

# ---- Giai đoạn chạy: chỉ JRE 17 + jar ----
FROM eclipse-temurin:17-jre-alpine
RUN addgroup -S -g 1001 app && adduser -S -u 1001 -G app app
WORKDIR /app
COPY --from=build /src/build/libs/shoplite.jar app.jar
USER 1001
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]