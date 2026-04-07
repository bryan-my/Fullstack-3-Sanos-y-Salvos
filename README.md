# Sanos y Salvos 🐾
### Plataforma Inteligente para la localización y recuperación de mascotas perdidas

Este proyecto consiste en una solución tecnológica moderna diseñada para centralizar y organizar los reportes de mascotas extraviadas. Mediante una arquitectura de **microservicios**, el sistema facilita la colaboración entre dueños, clínicas veterinarias y municipalidades para automatizar el hallazgo de mascotas.

---

## 🚀 Módulos del Sistema
La plataforma se divide en tres pilares fundamentales:
* **Gestión de Mascotas:** Registro estructurado con características físicas y fotos.
* **Geolocalización:** Procesamiento de coordenadas para mapas de incidencia.
* **Motor de Coincidencias:** Algoritmo inteligente de búsqueda automática.

---

## 🏗️ Arquitectura Técnica
El sistema utiliza un enfoque de microservicios contenerizados para asegurar escalabilidad y resiliencia.

### Componentes de Infraestructura:
* **API Gateway (Puerto 8080):** Punto de entrada y seguridad perimetral.
* **Eureka Server (Puerto 8761):** Service Discovery para localización dinámica.
* **RabbitMQ (Puerto 5672):** Mensajería asíncrona para el motor de coincidencias.
* **Config Server (Puerto 8888):** Gestión centralizada de configuraciones.

---

## 🛠️ Stack Tecnológico
* **Frontend:** React con componentes reutilizables (NPM).
* **Backend:** Spring Boot (Java 17) con arquitectura de capas.
* **Persistencia:** PostgreSQL con bases de datos independientes por servicio.
* **Seguridad:** Autenticación mediante JWT y Spring Security.

---

## 🐳 Despliegue con Docker
La infraestructura completa está orquestada mediante **Docker Compose**, definiendo redes internas y volúmenes persistentes para evitar la pérdida de datos.

### Beneficios del diseño:
* **Aislamiento:** Cada microservicio corre en su propio contenedor.
* **Persistencia:** Los datos se mantienen entre reinicios mediante volúmenes.
* **Escalabilidad:** Posibilidad de replicar servicios de alta demanda.

---

## 🧠 Patrones de Diseño Implementados
* **Circuit Breaker:** Para prevenir caídas en cascada y asegurar disponibilidad.
* **Repository Pattern:** Desacoplamiento de la lógica de negocio y la persistencia.
* **BFF (Backend For Frontend):** Optimización de datos para la interfaz web.

---

## 📄 Documentación del Proyecto
En este repositorio se encuentran los entregables oficiales de la Evaluación Parcial N°1:
1.  **Informe Técnico:** Detalle de requerimientos, patrones y eficiencia.
2.  **Presentación Ejecutiva:** PPT con la defensa de arquitectura y diseño.

---
**Autor:** Bryan Jimenez  
**Fecha:** Abril 2026  
**Institución:** Duoc UC - Escuela de Informática y Telecomunicaciones
