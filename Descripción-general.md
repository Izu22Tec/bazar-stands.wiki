Descripción general

La solución propuesta es una aplicación en consola desarrollada en Java, con persistencia en archivos CSV, administrada en GitHub y con integración continua mediante Travis CI.

* Componentes principales:

*** Cliente / Consola:**

* Interfaz de línea de comandos donde opera el administrador del bazar.

*** **Aplicación Java (bazar-stands):****

* Paquete ui: menús de consola.

* Paquete service: lógica de negocio.

* Paquete domain: entidades del sistema.

* Paquete persistence: lectura/escritura de CSV.

* **Almacenamiento:**

* Archivos CSV en carpeta db/ (vendedores.csv, stands.csv, reservaciones.csv, pagos.csv, admins.csv).

* **Repositorio y gestión de código:**

* GitHub con ramas master y develop.

* Issues, milestones y pull requests.

* **Administración de proyectos:**

* Tablero Trello/Gitlo o Zube para gestionar las tareas.

* **Integración continua:**

* Travis CI ejecutando pruebas JUnit en cada push.


DIAGRAMA DE ARQUITECTURA


![alt](https://github.com/Izu22Tec/bazar-stands/blob/master/Dibujo%2019.png)

