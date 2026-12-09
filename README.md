# ALCRISA · Control de almacén (demo)

Demo de un sistema de inventario para **ALCRISA S.A.S.**, empresa de alquiler, venta, mantenimiento y transporte de equipos electromecánicos. Sirve para controlar lo que sale del almacén, lo que se presta y quién lo tiene.

> Demo con datos de ejemplo. Los mensajes de correo y WhatsApp y la cámara con IA son simulados.

## Identidad

Usa los colores del portafolio de ALCRISA (azul #003b8d, celeste #44a8db / #88c2e9, amarillo #ffdd32), el logo y a **PALCRI**, la mascota, que guía el registro paso a paso. Las imágenes están en `assets/`.

## Módulos

- **Panel del dueño:** quién tiene qué en este momento, préstamos vencidos, ítems bajo el stock mínimo, salidas de los últimos 7 días y actividad reciente.
- **Inventario:** equipos, herramientas, repuestos y consumibles, con búsqueda, filtros, ubicación y stock mínimo.
- **Registrar:** asistente de tres pasos (qué vas a hacer, qué equipo, quién lo lleva y cuándo vuelve) con PALCRI indicando qué falta. Funciona con lector de código de barras (USB/Bluetooth en modo teclado). El historial se puede copiar para Excel.
- **Cotizaciones:** las solicitudes llegan por WhatsApp o correo, se arma un borrador automático con la tabla de tarifas (editable) y solo se envía cuando el personal da el visto bueno. Queda registrado quién aprobó y cuándo.
- **Préstamos y salidas:** activos, vencidos y devueltos, con recordatorio por WhatsApp al empleado.
- **Cámara IA (simulada):** detecta qué saca cada empleado y lo cruza con los movimientos escaneados. Si algo sale sin registro, genera una alerta.
- **Códigos de barras:** etiquetas Code 128 por ítem y generador de código libre.
- **Notificaciones:** correo y WhatsApp del dueño, con reglas configurables por tipo de evento.

## Cómo abrirlo

Es un solo archivo: abra `index.html` en el navegador. Los datos se guardan en el `localStorage` del navegador y se pueden reiniciar desde **Notificaciones → Reiniciar datos del demo**.

Librería externa: [JsBarcode](https://github.com/lindell/JsBarcode) 3.11.6 (cdnjs).

## Qué falta para la versión de producción

| Parte | Propuesta |
|---|---|
| Backend y base de datos | API (Node.js o PHP) con PostgreSQL/MySQL, usuarios y roles (dueño, almacenista, técnico) |
| Correo | SMTP corporativo o un servicio transaccional |
| WhatsApp | WhatsApp Business Cloud API (Meta) con plantillas aprobadas |
| Cámara | Cámara IP (RTSP), equipo local con GPU, detector YOLO entrenado con fotos de los equipos de ALCRISA e identificación del empleado por rostro o por carné con QR. Cruce automático con los movimientos de los últimos 15 minutos y clip de evidencia en cada alerta |
| Cotizaciones | Webhook de WhatsApp Cloud API + lectura de correo (Gmail/Outlook API o IMAP); un modelo de lenguaje extrae equipo, cantidad, fechas y ciudad en JSON; precios desde la tabla de tarifas; PDF con consecutivo; envío solo tras aprobación |
| Etiquetas | Impresión directa en impresora térmica (Zebra/TSC) |
| Auditoría | Registro inmutable de movimientos, firma de entrega y devolución |

---
Desarrollado por GONDA Soluciones Digitales.
