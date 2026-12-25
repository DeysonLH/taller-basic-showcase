# Taller Basic

Sistema de escritorio sin internet para talleres mecánicos. Sigue cada orden de trabajo desde el ingreso hasta la entrega y guarda los registros en la computadora del taller.

[English version](README.md)

> Es un producto comercial en desarrollo, por eso el código es privado. Esta página muestra qué hace y cómo está construido.

![Panel](screenshots/dashboard.png)

## Qué hace

- **Órdenes de trabajo** con etapas fijas e historial de cada cambio.
- **Clientes y vehículos,** con el historial de servicio por placa.
- **Órdenes en PDF** con el logo del taller y un mensaje listo para WhatsApp.
- **Cierre diario** y reportes por fecha, estado, técnico y servicio.
- **Respaldos automáticos** al iniciar, cada hora y al cerrar.

![Vehículos](screenshots/vehicles.png)

## Cómo está construido

Tauri 2 con núcleo en Rust, interfaz en React y TypeScript, y SQLite local. Los precios se guardan en céntimos, las órdenes antiguas conservan su precio original y las contraseñas usan Argon2.

## Estado

Versión 0.3.2, en desarrollo y todavía no lista para datos reales. Los PDF no son comprobantes tributarios. Las capturas vienen del modo demo, con datos ficticios.

---
© 2026 Deyson Loroña. Publicado como portafolio. Todos los derechos reservados: no se autoriza copiar, vender ni redistribuir este trabajo.
