Introducción
CQRSDDDDataRest es un proyecto que implementa un sistema de gestión de pagos utilizando una arquitectura basada en CQRS (Command Query Responsibility Segregation) y DDD (Domain-Driven Design). Desarrollado en .NET, el sistema emplea patrones modernos para el manejo de datos, validación de dominio y comunicación con una base de datos PostgreSQL a través de servicios REST.

Características Principales
Modelado del dominio de pagos mediante Entidades y Value Objects (Pago, Monto, MetodoPago).

Validaciones de negocio encapsuladas dentro del dominio.

Uso de DTOs para desacoplar las capas de persistencia y dominio.

Deserialización robusta con manejo de formatos numéricos y cadenas de texto.

Servicio de acceso a datos PostgresPagoService que interactúa con una API REST.

Mapeo entre DTOs y modelos de dominio para mantener la integridad de los datos.

Estructura del Proyecto
El proyecto está organizado en las siguientes carpetas:

Domain: Contiene las entidades, value objects y lógica de negocio.

Application: Incluye los casos de uso y servicios de aplicación.

Infrastructure: Implementaciones concretas de repositorios y servicios externos.

API: Punto de entrada del sistema, define los controladores y rutas REST.

Requisitos Previos
.NET SDK 6.0 o superior.

Base de datos PostgreSQL en funcionamiento.

Herramienta de gestión de dependencias como NuGet.
