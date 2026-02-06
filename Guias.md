# Guías

## 1) Configurar el proyecto
1. Instala JDK 25.
2. Instala Maven.
3. Abre el proyecto en IntelliJ y confirma que usa Java 25.

## 2) Ejecutar desde IDE
Ejecuta la clase:
- `mx.tecmilenio.citas.App`

## 3) Compilar y ejecutar FAT JAR
En la raíz del repositorio:
```bash
mvn clean package
java -jar target/sistema-citas-1.0.0.jar
```

## 4) Base de datos local `db/`
- Si no existe `db/` o faltan archivos, el programa los crea automáticamente.
- Los CSV no se suben al repositorio (por el `.gitignore` dentro de `db/`).
