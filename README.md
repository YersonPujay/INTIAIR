INTI AIR · Sistema de reservas de vuelos
Aplicación web para una aerolínea: los pasajeros buscan vuelos, eligen asiento, compran y hacen check-in en línea; el personal administra vuelos, flota, rutas, reservas y usuarios desde un panel con reportes.

Proyecto Maven (WAR) para Apache Tomcat 9, Java 11 y MySQL.

Funcionalidades
Pasajero

Registro, inicio de sesión (también con Google) y recuperación de contraseña por correo.
Búsqueda de vuelos por origen, destino y fecha, con detalle de cada vuelo.
Selección de asientos en el mapa de cabina (hasta 5 por compra).
Compra con pago simulado y código de reserva (PNR).
Check-in en línea y pase de abordar con código QR y código de barras.
Historial de reservas, cancelación con reembolso según el plazo y perfil con foto.
Consulta pública del estado de vuelos.
Administrador

Panel con indicadores.
Gestión de vuelos, aeronaves y rutas.
Gestión de reservas, usuarios y lista de pasajeros por vuelo.
Reportes de ventas filtrables.
Tecnologías
Java 11, Servlets, JSP, JSTL y EL, con patrón MVC, DAO y DTO sobre JDBC.
JSF 2.3 (Mojarra): Managed Beans, Facelets, navegación, conversores y validadores, h:dataTable, etiquetas propias y Resource Bundles.
API REST con Jersey y JSON con Jackson.
Bootstrap 5.
MySQL 8 o MariaDB (XAMPP).
Requisitos
JDK 11 o superior.
Apache Tomcat 9.
MySQL 8, o MariaDB con XAMPP.
NetBeans (o Maven 3 desde la consola).
Instalación
1. Base de datos
Inicia MySQL (en XAMPP, el módulo MySQL).
Abre phpMyAdmin o MySQL Workbench e importa sql/INTIAIR.sql. El script crea la base intiair_final, sus tablas y los datos iniciales.
Al terminar debe mostrarse el mensaje INSTALAR completado.
La primera línea del script define el modo de ejecución:

Modo	Uso
INSTALAR	Instalación nueva. Si la base ya tiene tablas, no modifica nada.
MIGRAR	Actualiza una instalación anterior sin borrar datos.
REINICIAR	Borra vuelos, reservas y pasajeros. Úsalo solo si quieres empezar de cero.
Los datos iniciales incluyen aeropuertos, aeronaves, rutas y la cuenta de administrador. No incluyen vuelos: créalos desde el panel de administración para que aparezcan en la búsqueda.

2. Configuración
La aplicación lee sus datos de conexión desde un archivo externo llamado intiair.properties, que no se sube al repositorio.

Copia intiair.properties.ejemplo con el nombre intiair.properties en una de estas ubicaciones:
Tu carpeta de usuario, por ejemplo C:\Users\<tu-usuario>\intiair.properties.
La carpeta conf de Tomcat.
Completa los valores:
Clave	Descripción
INTIAIR_DB_URL	jdbc:mysql://localhost:3306/intiair_final?useSSL=false&allowPublicKeyRetrieval=true
INTIAIR_DB_USER	Usuario de MySQL (en XAMPP: root).
INTIAIR_DB_PASSWORD	Contraseña de MySQL (en XAMPP suele estar vacía).
INTIAIR_SMTP_USER	Correo que envía los códigos de recuperación (opcional).
INTIAIR_SMTP_PASSWORD	Contraseña de aplicación de ese correo (opcional).
INTIAIR_SMTP_FROM	Remitente de los correos (opcional).
INTIAIR_GOOGLE_CLIENT_ID	ID de cliente de Google para iniciar sesión con Google (opcional).
No subas intiair.properties ni contraseñas reales al repositorio.

3. Ejecución
Abre la carpeta del proyecto (la que contiene pom.xml) en NetBeans.
Registra Tomcat 9 como servidor del proyecto.
Si usas XAMPP, deja detenido el Tomcat de XAMPP, porque también usa el puerto 8080.
Ejecuta Clean and Build y luego Run.
Abre http://localhost:8080/INTIAIR/
Acceso de administrador
Correo: admin@intiair.com
Contraseña: [COMPLETAR]
Cambia esta contraseña si publicas la aplicación.

API REST
Base: http://localhost:8080/INTIAIR/api/v1

Método	Ruta	Descripción
GET	/vuelos	Lista de vuelos disponibles
GET	/vuelos/{id}	Detalle de un vuelo
GET	/vuelos/{id}/asientos	Mapa de asientos de un vuelo
GET	/ciudades	Ciudades con aeropuerto
GET	/reservas	Reservas del pasajero con sesión iniciada
GET	/reservas/{pnr}	Reserva por código PNR (requiere sesión)
POST	/reservas/{id}/checkin	Check-in de una reserva (requiere sesión)
DELETE	/reservas/{id}	Cancelación de una reserva (requiere sesión)
Crear, modificar y cancelar vuelos, así como consultar rutas, aeronaves e indicadores, requiere una sesión de administrador.

Estructura
INTIAIR/
├── pom.xml
├── intiair.properties.ejemplo
├── sql/INTIAIR.sql
└── src/main/
    ├── java/com/intiair/
    │   ├── api/         API REST
    │   ├── controller/  Servlets
    │   ├── dao/         Acceso a datos
    │   ├── dto/         Objetos de datos
    │   ├── filter/      Seguridad y sesión
    │   ├── jsf/         Managed Beans, conversores y validadores
    │   └── util/        Configuración y utilidades
    ├── resources/       Textos (Resource Bundle)
    └── webapp/          Vistas JSP y JSF, CSS, JS e imágenes
Nota
Los pagos son simulados: la aplicación no realiza cobros reales.

