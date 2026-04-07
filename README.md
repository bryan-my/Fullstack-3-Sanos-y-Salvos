# Sanos y Salvos 🐾
### Plataforma Inteligente para la localización y recuperación de mascotas perdidas

[cite_start]Este proyecto consiste en una solución tecnológica moderna diseñada para centralizar y organizar los reportes de mascotas extraviadas[cite: 94]. [cite_start]Mediante una arquitectura de **microservicios**, el sistema facilita la colaboración entre dueños, clínicas veterinarias y municipalidades para automatizar el hallazgo de mascotas[cite: 95].

---

## 🚀 Módulos del Sistema
[cite_start]La plataforma se divide en tres pilares fundamentales[cite: 96]:
* [cite_start]**Gestión de Mascotas:** Registro estructurado con características físicas y fotos[cite: 195].
* [cite_start]**Geolocalización:** Procesamiento de coordenadas para mapas de incidencia[cite: 197].
* [cite_start]**Motor de Coincidencias:** Algoritmo inteligente de búsqueda automática[cite: 199].

---

## 🏗️ Arquitectura Técnica
[cite_start]El sistema utiliza un enfoque de microservicios contenerizados para asegurar escalabilidad y resiliencia[cite: 152].



### Componentes de Infraestructura:
* [cite_start]**API Gateway (Puerto 8080):** Punto de entrada y seguridad perimetral[cite: 135].
* [cite_start]**Eureka Server (Puerto 8761):** Service Discovery para localización dinámica[cite: 137].
* [cite_start]**RabbitMQ (Puerto 5672):** Mensajería asíncrona para el motor de coincidencias[cite: 145].
* [cite_start]**Config Server:** Gestión centralizada de configuraciones[cite: 138].

---

## 🛠️ Stack Tecnológico
* [cite_start]**Frontend:** React con componentes reutilizables (NPM)[cite: 131].
* [cite_start]**Backend:** Spring Boot (Java 17) con arquitectura de capas[cite: 100, 107].
* [cite_start]**Persistencia:** PostgreSQL con bases de datos independientes por servicio[cite: 111, 142].
* [cite_start]**Seguridad:** Autenticación mediante JWT y Spring Security[cite: 139].

---

## 🐳 Despliegue con Docker
[cite_start]La infraestructura completa está orquestada mediante **Docker Compose**, definiendo redes internas y volúmenes persistentes para evitar la pérdida de datos[cite: 154, 238].



---

## 🧠 Patrones de Diseño Implementados
* [cite_start]**Circuit Breaker:** Para prevenir caídas en cascada y asegurar disponibilidad[cite: 103].
* [cite_start]**Repository Pattern:** Desacoplamiento de la lógica de negocio y la persistencia[cite: 102].
* [cite_start]**BFF (Backend For Frontend):** Optimización de datos para la interfaz web[cite: 119].

---

## 📄 Documentación del Proyecto
[cite_start]En este repositorio se encuentran los entregables oficiales de la Evaluación Parcial N°1[cite: 173]:
1.  [cite_start]**Informe Técnico:** Detalle de requerimientos, patrones y eficiencia[cite: 71].
2.  [cite_start]**Presentación Ejecutiva:** PPT con la defensa de arquitectura y diseño[cite: 185].

---
**Autor:** Bryan Jimenez  
**Fecha:** Abril 2026  
[cite_start]**Institución:** Duoc UC - Escuela de Informática y Telecomunicaciones [cite: 71]
