# ADR-003: Uso de Liquibase para versionamiento de base de datos

## 📌 Contexto
El modelo actual se encuentra definido en un único archivo SQL sin control de versiones.

## ❗ Problema
No existe trazabilidad de cambios ni posibilidad de controlar versiones del esquema de base de datos.

## ✅ Decisión
Adoptar Liquibase como herramienta para gestionar el versionamiento del esquema mediante changelogs organizados por dominio funcional.

## ⚙️ Justificación técnica
Permite versionar el esquema, aplicar cambios controlados, realizar rollback y mantener historial de modificaciones.

## 🔄 Consecuencias
- Mayor control del esquema de base de datos
- Curva de aprendizaje inicial
- Mejora en el trabajo colaborativo