# Aurora - Sistema de Reservas

Sistema de gestión de reservas para servicios de belleza desarrollado con Django.

## Diseño del Sistema

El proyecto implementa **Domain-Driven Design (DDD)** con arquitectura en capas:
- **Dominio** - Lógica de negocio e interfaces
- **Aplicación** - Orquestación de casos de uso
- **Infraestructura** - Persistencia y servicios externos
- **Presentación** - Vistas web y API REST

Utiliza patrones como Repository, Builder, Factory y Dependency Injection para mantener el código desacoplado y testeable.

## Funcionalidades

- Gestión de servicios y clientes
- Creación y cancelación de reservas
- Validación de disponibilidad en tiempo real
- Notificaciones por email
- API REST completa

## Tecnologías

Django | Django REST Framework | Python | SQLite
