# INTI AIR · Sistema de reservas de vuelos

Los pasajeros pueden buscar vuelos, elegir hasta cinco asientos por compra y hacer el check-in en línea. El equipo de la aerolínea gestiona vuelos, flota, rutas, reservas y usuarios desde un panel con reportes.

**Java 11 · Maven (WAR) · Apache Tomcat 9 · MySQL**

[Instalación](#instalación) · [API REST](#api-rest) · [Estructura](#estructura) · [Código de la reserva](src/main/java/com/intiair/dao/ReservaDAO.java#L98-L152)

> Los pagos son simulados. La aplicación no realiza cobros reales.

## Funcionalidades

### Pasajero

- Registro, inicio de sesión (también con Google) y recuperación de contraseña por correo.
- Búsqueda de vuelos por origen, destino y fecha, con detalle de cada vuelo.
- Selección de asientos en el mapa de cabina (hasta 5 por compra).
- Compra con pago simulado y código de reserva (PNR).
- Check-in en línea y pase de abordar con código QR y código de barras.
- Historial de reservas, cancelación con reembolso según el plazo y perfil con foto.
- Consulta pública del estado de vuelos.

### Administrador

- Panel con indicadores.
- Gestión de vuelos, aeronaves y rutas.
- Gestión de reservas, usuarios y lista de pasajeros por vuelo.
- Reportes de ventas filtrables.

### ¿Cómo se evita reservar un mismo asiento dos veces?

El método [`ReservaDAO.crear`](src/main/java/com/intiair/dao/ReservaDAO.java#L98-L152) abre una transacción y bloquea la fila del vuelo con `SELECT ... FOR UPDATE`. Antes de confirmar la compra comprueba si alguien ya ocupó uno de los asientos. Si hay un conflicto, revierte la operación para que la compra no quede a medias.

## Tecnologías

- Java 11, Servlets, JSP, JSTL y EL, con patrón MVC, DAO y DTO sobre JDBC.
- JSF 2.3 (Mojarra) con Managed Beans, Facelets, navegación, conversores y validadores, `h:dataTable`, etiquetas propias y Resource Bundles.
- API REST con Jersey y JSON con Jackson.
- Bootstrap 5.
- MySQL 8 o MariaDB (XAMPP).

## Requisitos

- JDK 11 o superior.
- Apache Tomcat 9.
- MySQL 8, o MariaDB con XAMPP.
- NetBeans (o Maven 3 desde la consola).

## Instalación

### 1. Preparar la base de datos

1. Inicia MySQL. Si usas XAMPP, arranca el módulo MySQL.
2. Para una instalación nueva, comprueba que la primera línea de [INTIAIR.sql](sql/INTIAIR.sql) seleccione `INSTALAR`. Importa el archivo en phpMyAdmin o MySQL Workbench.
3. Verifica el mensaje `INSTALAR completado`. El script crea la base `intiair_final`, sus tablas y los datos iniciales.

| Modo | Uso |
| --- | --- |
| `INSTALAR` | Instalación nueva. Si la base ya tiene tablas, no modifica nada. |
| `MIGRAR` | Aplica los cambios de migración a una instalación existente. |
| `REINICIAR` | **Borra vuelos, reservas y pasajeros.** Evita este modo si necesitas conservar los datos. |

### 2. Configurar la conexión

Copia [intiair.properties.ejemplo](intiair.properties.ejemplo) como `intiair.properties` en una de estas ubicaciones. Si ya tienes el archivo, revisa su contenido antes de sustituirlo.

- Tu carpeta de usuario, por ejemplo `C:\Users\<tu-usuario>\intiair.properties` en Windows.
- La carpeta `conf` de Tomcat.

| Clave | Descripción |
| --- | --- |
| `INTIAIR_DB_URL` | `jdbc:mysql://localhost:3306/intiair_final?useSSL=false&allowPublicKeyRetrieval=true` |
| `INTIAIR_DB_USER` | Usuario de MySQL (en XAMPP suele ser `root`). |
| `INTIAIR_DB_PASSWORD` | Contraseña de MySQL (en XAMPP suele estar vacía). |
| `INTIAIR_SMTP_USER` | Correo que envía los códigos de recuperación (opcional). |
| `INTIAIR_SMTP_PASSWORD` | Contraseña de aplicación de ese correo (opcional). |
| `INTIAIR_SMTP_FROM` | Remitente de los correos (opcional). |
| `INTIAIR_GOOGLE_CLIENT_ID` | ID de cliente de Google para iniciar sesión con Google (opcional). |

> Mantén `intiair.properties` y las contraseñas reales fuera del repositorio.

### 3. Ejecutar en NetBeans

1. Abre la carpeta que contiene [pom.xml](pom.xml) y selecciona Tomcat 9 como servidor.
2. Si usas XAMPP, mantén detenido su módulo Tomcat para evitar que dos servidores intenten usar el puerto `8080`.
3. Ejecuta **Clean and Build** y luego **Run**.
4. Abre [INTI AIR en tu equipo](http://localhost:8080/INTIAIR/).

### 4. Probar la primera reserva

La instalación incorpora aeropuertos, aeronaves, rutas y la cuenta de administración. **El catálogo de vuelos empieza vacío.** Crea un vuelo desde el panel de administración. Después, como pasajero, busca el mismo origen, destino y fecha, elige un asiento y completa la compra simulada. Comprueba que la reserva aparezca en el historial con su código PNR.

### Acceso de administrador

Correo: admin@intiair.com
Contraseña: [COMPLETAR]
Cambia esta contraseña si publicas la aplicación.

## API REST

La URL base local es `http://localhost:8080/INTIAIR/api/v1`. Para comprobar la conexión después de desplegar el proyecto, abre [la lista de ciudades](http://localhost:8080/INTIAIR/api/v1/ciudades).

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/vuelos` | Lista de vuelos disponibles |
| `GET` | `/vuelos/{id}` | Detalle de un vuelo |
| `GET` | `/vuelos/{id}/asientos` | Mapa de asientos de un vuelo |
| `GET` | `/ciudades` | Ciudades con aeropuerto |
| `GET` | `/reservas` | Reservas del pasajero con sesión iniciada |
| `GET` | `/reservas/{pnr}` | Reserva por código PNR (requiere sesión) |
| `POST` | `/reservas/{id}/checkin` | Check-in de una reserva (requiere sesión) |
| `DELETE` | `/reservas/{id}` | Cancelación de una reserva (requiere sesión) |

Crear, modificar y cancelar vuelos, así como consultar rutas, aeronaves e indicadores, requiere una sesión de administrador.

## Estructura

```text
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
```
