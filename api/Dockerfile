FROM maven:3.9.5-eclipse-temurin-17 AS build
WORKDIR /app

COPY pom.xml .

COPY aplicacion/ ./aplicacion
COPY core/ ./core
COPY dominio/ ./dominio
COPY infraestructura/ ./infraestructura
COPY presentacion/ ./presentacion

RUN mvn clean package -DskipTests

FROM eclipse-temurin:17-jre-jammy

WORKDIR /app

COPY --from=build /app/presentacion/target/*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
