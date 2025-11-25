# --- Construcción de la app ---
FROM maven:3.9.6-eclipse-temurin-17 AS build
WORKDIR /app

# Copia el pom y descarga dependencias
COPY pom.xml .
RUN mvn -B dependency:go-offline

# Copia el código fuente
COPY src ./src

# Construye el jar
RUN mvn -B clean package -DskipTests

# --- Imagen final ---
FROM eclipse-temurin:17-jdk
WORKDIR /app

# Copiamos el jar construido
COPY --from=build /app/target/*.jar app.jar

EXPOSE 8761

ENTRYPOINT ["java", "-jar", "app.jar"]
