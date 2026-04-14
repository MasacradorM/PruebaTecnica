# ADR-001: Implementación de dominio de notificaciones

## 📌 Contexto
El sistema actual gestiona operaciones de vuelos, reservas y pagos, pero no cuenta con un mecanismo para notificar eventos importantes a los usuarios.

## ❗ Problema
La ausencia de un sistema de notificaciones limita la comunicación con los clientes sobre cambios de vuelos, confirmaciones y alertas importantes.

## ✅ Decisión
Se implementará un nuevo dominio funcional denominado **Notifications**, encargado de gestionar el envío de notificaciones a los usuarios.

## ⚙️ Justificación técnica
Permite desacoplar la lógica de comunicación del resto del sistema, facilitando escalabilidad y mantenimiento. Además, mejora la experiencia del usuario.

## 🔄 Consecuencias
- Se agregan nuevas tablas como `notification` y `notification_type`
- Aumenta la complejidad del sistema
- Mejora la comunicación con usuarios