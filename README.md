Proyecto Tienda de Libros

Este es un proyecto de una aplicación de escritorio para la gestión de una tienda de libros, desarrollado en Java utilizando el framework Swing para la interfaz gráfica y el framework Spring para la lógica de negocio y la gestión de dependencias.
-----------------
Visión General

La aplicación proporciona una interfaz gráfica de usuario (GUI) para realizar operaciones CRUD (Crear, Leer, Actualizar y Eliminar) sobre una base de datos de libros. La ventana principal muestra un formulario para ingresar los datos de un libro y una tabla que lista todos los libros existentes en el sistema.

------------------------
Tecnologías Utilizadas

Java: Lenguaje de programación principal.

Swing: Para la construcción de la interfaz gráfica de usuario de escritorio.

Spring Framework: Utilizado para la inyección de dependencias (@Autowired) y la gestión de componentes (@Component).

IntelliJ GUI Designer: Para el diseño visual y la estructura del formulario (.form).

---------------------------
Funcionalidades Principales

La aplicación "Tienda de Libros"  permite al usuario realizar las siguientes acciones:


Listar Libros: Al iniciar, la aplicación carga y muestra todos los libros de la base de datos en una tabla. La tabla muestra las columnas: "Id", "Libro", "Autor", "Precio" y "Existencias".


Agregar un Libro: El usuario puede rellenar los campos de texto del formulario (Libro, Autor, Precio, Existencias) y presionar el botón "Agregar" para guardar un nuevo libro en la base de datos.


Modificar un Libro: Al seleccionar una fila de la tabla, los datos del libro se cargan automáticamente en los campos del formulario. El usuario puede editar la información y guardar los cambios presionando el botón 

"Modificar".


Eliminar un Libro: El usuario puede seleccionar un libro de la tabla y presionar el botón "Eliminar" para borrar permanentemente el registro de la base de datos.


Limpiar el Formulario: El botón "Limpiar Formulario" borra todos los datos ingresados en los campos de texto, facilitando la adición de un nuevo libro.
