# ADR-005: Contenerización del entorno con Docker

## 📌 Contexto
Se necesita un entorno reproducible para ejecutar la base de datos y herramientas asociadas.

## ❗ Problema
La configuración manual genera inconsistencias entre entornos de desarrollo.

## ✅ Decisión
Utilizar Docker para contenerizar PostgreSQL y Liquibase mediante un archivo `docker-compose.yml`.

## ⚙️ Justificación técnica
Permite portabilidad, consistencia entre entornos y facilidad de despliegue.

## 🔄 Consecuencias
- Mayor facilidad de despliegue
- Requiere conocimientos básicos de Docker
- Mejora la integración continua