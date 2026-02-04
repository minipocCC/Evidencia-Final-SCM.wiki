# Guías

Esta sección explica cómo configurar, ejecutar y generar un archivo JAR ejecutable del proyecto.

---

## Configuración del proyecto

1. Instalar JDK 11.
2. Instalar un IDE Java (NetBeans recomendado).
3. Clonar el repositorio desde GitHub.
4. Abrir el proyecto en el IDE.
5. Verificar que exista la carpeta `db` en la raíz del proyecto.
6. Ejecutar la clase principal.

---

## Ejecución del programa

1. Abrir el proyecto en NetBeans.
2. Ejecutar la clase `Main`.
3. Iniciar sesión con un usuario administrador.
4. Usar el menú para:
   - Registrar doctores.
   - Registrar pacientes.
   - Crear citas.
   - Relacionar citas con doctores y pacientes.
5. Los datos se guardan en archivos CSV dentro de la carpeta `db`.

---

## Crear un JAR ejecutable (FAT JAR)

1. En NetBeans, ir a **Clean and Build Project**.
2. El JAR se generará en la carpeta `dist`.
3. Asegurarse de que incluya todas las dependencias.
4. Para ejecutarlo desde consola:

   ```bash
   java -jar NombreDelProyecto.jar
