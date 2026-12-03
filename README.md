# Listado de tareas

Aplicación web en Java para registrar usuarios, iniciar sesión y administrar tareas con título, descripción y fecha de vencimiento. Permite editar y eliminar tareas e insertar una tarea antes o después de otra en el listado.

## Cómo está hecho

- Java 8, Jakarta EE 8, JSP y servlets.
- [`MetodosTabla.java`](ListadoTarea/src/main/java/com/umariana/listadotarea/MetodosTabla.java) implementa una lista enlazada y guarda las tareas en un archivo de texto.
- [Servlets](ListadoTarea/src/main/java/servlets) para autenticación, registro y operaciones del listado.
- [Vistas JSP](ListadoTarea/src/main/webapp) para el acceso, el registro y la gestión de tareas.

## Ejecutar en local

Con un JDK compatible con Java 8, Maven y un servidor compatible con Jakarta EE 8:

```sh
cd ListadoTarea
mvn clean package
```

Despliega `target/ListadoTarea-1.0.war` y abre el contexto asignado. Registra un usuario de prueba y crea una tarea. El servidor necesita permiso de escritura en el directorio de la aplicación desplegada para guardar el listado.
