# Proyecto

Esta sección describe los componentes principales del sistema, incluyendo el diagrama de flujo, el diagrama de clases y la explicación de cada clase utilizada en la aplicación.

---

## Diagrama de flujo

El diagrama de flujo representa la lógica general del programa, desde el inicio de sesión hasta la administración de doctores, pacientes y citas.  
(Insertar aquí la imagen del diagrama de flujo que se incluyó en la evidencia del proyecto.)

---

## Diagrama de clases

El sistema está estructurado mediante programación orientada a objetos.  
(Insertar aquí la imagen del diagrama de clases.)

Las clases principales son:

### **Clase Doctor**
- Representa a un doctor del consultorio.
- **Atributos:** id, nombre, especialidad.
- **Métodos:** getters, setters, toString.

### **Clase Paciente**
- Representa a un paciente registrado.
- **Atributos:** id, nombre.
- **Métodos:** getters, setters, toString.

### **Clase Cita**
- Representa una cita médica.
- **Atributos:** id, fecha, hora, motivo, doctor, paciente.
- **Métodos:** getters, setters, toString.

### **Clase Administrador**
- Controla el acceso al sistema.
- **Atributos:** usuario, contraseña.
- **Métodos:** validación de credenciales.

### **Clase GestorArchivos**
- Maneja la lectura y escritura de archivos CSV.
- **Responsabilidad:** guardar y cargar doctores, pacientes y citas.

### **Clase Principal (Main)**
- Contiene el menú principal.
- Gestiona el flujo del programa.
- Llama a las funciones de registro, creación de citas y validación.

---

## Propósito general del diseño

El diseño modular permite:
- Separar responsabilidades.
- Facilitar el mantenimiento.
- Garantizar claridad en la estructura del código.
- Asegurar que cada clase cumpla una función específica dentro del sistema.