# Seguimiento de Bolsines 📦🗺️

Sistema web para consultar en tiempo real la ubicación de los **bolsines** (bolsas precintadas con documentación) enviados entre comisiones médicas. El usuario ve en un mapa dónde está cada bolsín en tránsito y puede notificar su posición por email a la comisión de destino.

Proyecto académico de la materia **Diseño de Sistemas de Información** (Proyecto Práctico de Aplicación Integrador, PPAI) de **Ingeniería en Sistemas de Información – UTN Facultad Regional Villa María**, 2026. Implementa el caso de uso **CU36 – Consultar seguimiento de bolsines** a partir de los diagramas de análisis y diseño.

## Funcionalidades

- Listado de los bolsines en estado **Enviado** cuya comisión de origen es la del usuario logueado.
- **Mapa interactivo** con la posición de cada bolsín, obtenida de un rastreador GPS (simulado).
- Detalle de cada bolsín: número, precinto, comisión de origen y de destino.
- **Notificación por email** de la ubicación al gerente de la comisión de destino.
- Filtro por número de precinto, selector de usuarios de demostración, tema claro/oscuro y vista responsive para celulares.

## Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Backend | Java 17, Spring Boot 3, Spring Web (API REST), Maven |
| Persistencia | Spring Data JPA (Hibernate), PostgreSQL 16 |
| Infraestructura | Docker / Docker Compose |
| Frontend | Angular, TypeScript, Leaflet + OpenStreetMap |

## Diseño y arquitectura

El backend respeta la separación del modelo de análisis en **Boundary – Control – Entity**:

- **Boundary** (`boundary/`): interfaces con sistemas externos, como el rastreador `GPSTrackerXTR4500L` y `GoogleMapsBoundary`.
- **Control** (`control/GestorSeguimiento`): orquesta el caso de uso siguiendo el diagrama de secuencia.
- **Entity** (`model/`): clases del dominio (`Bolsin`, `CambioEstadoBolsin`, `Estado`, `ComisionMedica`, `Empleado`, `Usuario`, `Rol`), mapeadas a tablas con JPA.
- **Controllers** (`controller/`): exponen la API REST que consume el frontend.
- **Repositories** (`repository/`): acceso a datos con Spring Data JPA.

### Patrón Iterator (GoF)

Para recorrer los bolsines y quedarse solo con los que están en estado **Enviado** y pertenecen a la comisión de origen del usuario, se aplicó el patrón **Iterator**:

| Rol del patrón | Clase |
|---|---|
| Agregado (interfaz) | `IAgregado` |
| Agregado concreto | `GestorSeguimiento` (implementa `crearIterador()`) |
| Iterador (interfaz) | `IIterador`: `primero()`, `siguiente()`, `haFinalizado()`, `elementoActual()`, `comprobarFiltro()` |
| Iterador concreto | `IteradorBolsin` |

```java
IIterador iterador = crearIterador();
iterador.primero();
while (!iterador.haFinalizado()) {
    Bolsin b = (Bolsin) iterador.elementoActual(); // solo devuelve los que cumplen el filtro
    if (b != null) bolsinesEnviados.add(b);
    iterador.siguiente();
}
```

El gestor no conoce cómo está almacenada la colección ni la lógica del filtro. Esa responsabilidad queda encapsulada en `IteradorBolsin`, lo que permite cambiar el criterio de recorrido sin modificar el caso de uso.

Más detalle sobre el mapeo objeto-relacional en [PERSISTENCIA.md](PERSISTENCIA.md).

## API REST

| Método | Endpoint | Descripción |
|---|---|---|
| GET | `/api/seguimiento/iniciar` | Inicia la consulta y devuelve los bolsines enviados con su ubicación |
| POST | `/api/seguimiento/seleccionar/{numeroBolsin}` | Selecciona un bolsín y devuelve su detalle |
| POST | `/api/seguimiento/confirmar-email/{numeroBolsin}` | Confirma (o no) el envío del email al GCM de destino. Body: `{ "confirma": true }` |
| GET | `/api/demo/usuarios` | Lista los usuarios de demostración |
| POST | `/api/demo/login/{username}` | Cambia el usuario logueado (demo) |

## Cómo ejecutarlo

**Requisitos:** JDK 17, Node.js con npm y Docker Desktop.

1. **Base de datos.** Desde la raíz del proyecto:
   ```bash
   docker compose up -d
   ```
   Levanta PostgreSQL 16 en `localhost:5433`. Al iniciar el backend, Hibernate crea las tablas y `DataSeeder` carga datos de prueba.

2. **Backend.** Desde la carpeta `backend` (Windows, PowerShell):
   ```powershell
   .\run-backend.ps1
   ```
   El script descarga Maven automáticamente si no está instalado. Con Maven instalado también se puede usar `mvn spring-boot:run`. La API queda en `http://localhost:8080`.

3. **Frontend.** Desde la carpeta `frontend`:
   ```bash
   npm install
   npm start
   ```
   Abrir `http://localhost:4200`.

Los escenarios de prueba y los usuarios de demostración están detallados en [TUTORIAL_PRUEBAS.md](TUTORIAL_PRUEBAS.md).

## Capturas

<!-- Agregar capturas del mapa con los bolsines y del panel de detalle, por ejemplo: -->
<!-- ![Mapa de seguimiento](docs/mapa.png) -->

## Equipo

- **Federico Martín Villoria** – [GitHub](https://github.com/fedevilloria) · [LinkedIn](https://www.linkedin.com/in/federicovilloria/)
- <!-- Nombre y GitHub de cada integrante del equipo -->

Proyecto desarrollado con fines académicos.
