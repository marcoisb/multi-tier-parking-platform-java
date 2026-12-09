# 🅿️ Multi-Tier Parking Management & Booking Platform

Plataforma empresarial en Java diseñada bajo una **arquitectura multicapa (*Multi-Tier*)** desacoplada para la gestión de aparcamientos públicos y reserva de plazas geolocalizadas. El repositorio documenta la evolución arquitectónica completa del sistema: desde una capa de persistencia relacional con **JPA (EclipseLink)** y patrón **DAO**, hasta su despliegue como servicio distribuido cliente-servidor mediante **Java Servlets / JSON**, un cliente de escritorio interactivo en **Swing (`JXMapViewer2`)** y una aplicación web **MVC con JSP** y gestión de sesión.

## 🎯 Problema de Ingeniería Resuelto

En sistemas empresariales de movilidad, acoplar la interfaz de usuario directamente a la base de datos impide escalar el sistema o dar soporte a múltiples plataformas cliente (escritorio, web, móvil). Este proyecto resuelve ese reto mediante:

* **Inversión de dependencias y contrato de negocio (`IBookingService`):** Toda la lógica transaccional y reglas de dominio (control de aforo diario, límite de antelación de 15 días, unicidad de reserva por matrícula/fecha y ventanas de cancelación) residen en una capa de negocio aislada, permitiendo intercambiar implementaciones locales (JPA) por proxies remotos (`BookingRemoteService` sobre HTTP/JSON) sin alterar las capas superiores.

* **Evolución de persistencia transparente (In-Memory** $\rightarrow$ **JPA/ORM):** Transición limpia desde estructuras volátiles en memoria (`MapParkingDAO`) hacia persistencia relacional ORM con mapeo objeto-relacional 1:N (`Parking` $\leftrightarrow$ `Booking`), consultas JPQL y resolución dinámica de rutas de base de datos en tiempo de ejecución (`ServletContext`).

* **Soporte multi-cliente heterogéneo:** Un mismo núcleo de negocio alimenta simultáneamente a un cliente enriquecido de escritorio con visualización geoespacial en mapas y a un frontend web ligero renderizado en servidor bajo el patrón **Modelo-Vista-Controlador (MVC)**.

## 🏗️ Arquitectura del Sistema

El repositorio está estructurado en cuatro módulos evolutivos que reflejan la separación estricta de responsabilidades (*Separation of Concerns*):

```
multi-tier-parking-platform-java/
├── 01-core-persistence-jpa/         # Capa de Modelo, DAO Genérico, JPA (EclipseLink) y Lógica de Negocio
│   └── src/main/java/paa/parking/
│       ├── model/                   # Entidades JPA (@Entity Parking, Booking) con relación bidireccional 1:N
│       ├── persistence/             # Interfaz genérica DAO<T,K>, MapParkingDAO y JpaParkingDAO / JpaBookingDAO
│       └── business/                # Contrato IBookingService, reglas de negocio y excepciones de dominio
├── 02-desktop-client-swing/         # Cliente de Escritorio GUI (Swing + JXMapViewer2)
│   └── src/main/java/paa/parking/
│       ├── presentation/            # Ventana principal, diálogos modales CRUD y renderizado de mapas
│       └── business/                # BookingRemoteService: cliente HTTP que consume la API y parsea JSON
├── 03-web-api-servlets/             # Backend Distribuido (Apache Tomcat + Java Servlets + JSON)
│   └── src/paa/parking/controller/  # ParkingServer: Front-Controller HTTP con serialización JSON (json-simple)
└── 04-web-mvc-jsp/                  # Aplicación Web MVC (Servlet Controlador + Vistas JSP + Cookies)
    ├── src/paa/controller/          # ServletP5: enrutamiento de peticiones y despacho (RequestDispatcher)
    └── WebContent/                  # Vistas desacopladas (parkings.jsp, bookings.jsp) y control de estado

```

### Flujo de Comunicación Distribuida (Cliente-Servidor)

1. **Petición de Cliente (`Swing` o `Navegador Web`):** La capa de presentación invoca operaciones sobre la interfaz `IBookingService`. En el modo distribuido, `BookingRemoteService` serializa la acción y parámetros en una petición HTTP (`?accion=createBooking&...`).

2. **Enrutamiento y Lógica (`Tomcat` + `Servlet` + `JPA`):** El controlador (`ParkingServer` / `ServletP5`) delega la operación a `BookingService`, valida las reglas de negocio y ejecuta las transacciones ACID contra la base de datos relacional a través de `EntityManager` (JPA).

3. **Respuesta y Renderizado (`JSON` / `JSP`):** El servidor retorna la representación serializada en **JSON** (consumida por el cliente Swing para actualizar los marcadores geográficos en `ParkingMap`) o despacha los atributos hacia vistas **JSP** puras sin lógica de negocio incrustada.

## 🛠️ Stack Técnico y Estándares Aplicados

* **Lenguaje y Gestión de Construcción:** Java (JDK 8/15), Apache Maven (`pom.xml`, empaquetado `.jar` y `.war`).

* **Persistencia y ORM:** JPA (Jakarta/Java Persistence API), EclipseLink, JDBC (`UCanAccess` / SQL), JPQL.

* **Backend Web y Protocolos:** Java Servlets (`HttpServlet`), JSP (*JavaServer Pages*), Apache Tomcat 9, HTTP/REST-like, JSON (`json-simple`), gestión de estado mediante Cookies HTTP.

* **Frontend Desktop y Testing:** Java Swing (`JFrame`, `JDialog`, `JComboBox`, `JList`, `JToolbar`), `JXMapViewer2` (geolocalización sobre OpenStreetMap), JUnit 4/5.

* **Competencias Demostradas:** Arquitectura multicapa (N-Tier), patrón DAO genérico, patrón MVC, diseño orientado a contratos (interfaces), serialización JSON y testing unitario automatizado.

## 🔍 Guía Rápida de Revisión de Código

* **`01-core-persistence-jpa/.../business/BookingService.java`**: Implementación de las invariantes del dominio (validación de coordenadas, control de concurrencia de plazas por fecha y restricciones de cancelación).

* **`01-core-persistence-jpa/.../persistence/JpaDAO.java`**: Abstracción genérica de operaciones CRUD sobre `EntityManager` con manejo unificado de transacciones y `DAOException`.

* **`03-web-api-servlets/.../controller/ParkingServer.java`**: Inicialización dinámica del contexto de persistencia (`getServletContext().getRealPath()`) y despacho de acciones HTTP hacia respuestas JSON.

* **`02-desktop-client-swing/.../business/BookingRemoteService.java`**: Adaptador de red que implementa `IBookingService` de forma transparente para la interfaz Swing mediante peticiones HTTP y deserialización JSON.

## 📈 Posibles Mejoras Futuras (Roadmap)

* \[ \] Migrar el servidor de Servlets hacia **Spring Boot (Spring Web + Spring Data JPA)** exponiendo una API RESTful estándar con verbos HTTP (`GET`, `POST`, `DELETE`) y códigos de estado semánticos.

* \[ \] Sustituir la base de datos embebida por **PostgreSQL** gestionado mediante un *pool* de conexiones (**HikariCP**) y migraciones versionadas con **Flyway**.

* \[ \] Incorporar autenticación y autorización basada en **JWT (JSON Web Tokens)** para proteger las operaciones administrativas de creación de aparcamientos y gestión de reservas.
