# ADR-004: Estrategia de versionamiento con ramas develop, qa y main

## 📌 Contexto
Se requiere organizar el desarrollo del proyecto en equipo y controlar el flujo de cambios.

## ❗ Problema
No existe una estrategia definida para el versionamiento del repositorio.

## ✅ Decisión
Adoptar una estrategia de ramas:
- `main`: entorno de producción
- `qa`: entorno de pruebas
- `develop`: entorno de desarrollo

## ⚙️ Justificación técnica
Permite separar ambientes, validar cambios antes de producción y mantener estabilidad en el sistema.

## 🔄 Consecuencias
- Mejor control de versiones
- Mayor organización del equipo
- Requiere disciplina en el uso de ramas