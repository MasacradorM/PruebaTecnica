# ADR-002: Implementación de control de acceso basado en roles

## 📌 Contexto
El sistema incluye usuarios que requieren diferentes niveles de acceso.

## ❗ Problema
No existe una estrategia clara para controlar permisos diferenciados dentro del sistema.

## ✅ Decisión
Implementar un sistema RBAC (Role-Based Access Control) utilizando las tablas existentes como `security_role`, `security_permission`, `user_role` y `role_permission`.

## ⚙️ Justificación técnica
Permite controlar accesos de manera flexible, segura y escalable, asegurando que cada usuario tenga permisos adecuados según su rol.

## 🔄 Consecuencias
- Mayor seguridad en el sistema
- Incremento en la complejidad de gestión de permisos
- Necesidad de mantenimiento de roles y permisos