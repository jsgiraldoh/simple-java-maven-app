# Imagen base solo con el runtime de Java (más liviana y con menos CVEs que el JDK)
FROM eclipse-temurin:21-jre

# Crear un usuario sin privilegios para no ejecutar la app como root
RUN groupadd --system app && useradd --system --gid app --no-create-home app

# Configurar el directorio de trabajo
WORKDIR /app

# Copiar el archivo JAR al contenedor, con el usuario sin privilegios como dueño
COPY --chown=app:app *.jar /app/my-app.jar

# Ejecutar como usuario sin privilegios
USER app

# Especificar el comando para ejecutar la aplicación
ENTRYPOINT ["java", "-jar", "/app/my-app.jar"]
