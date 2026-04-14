# 📄 ANÁLISIS DE DOMINIOS DEL MODELO DE BASE DE DATOS

---

## 📌 Introducción

El presente documento tiene como propósito analizar el modelo de base de datos proporcionado en el archivo `modelo_postgresql.sql`. Este modelo representa un sistema robusto orientado a la gestión de operaciones de una aerolínea, incluyendo clientes, vuelos, reservas, pagos y facturación.

El análisis se enfoca en identificar los dominios funcionales del sistema, comprendiendo la organización lógica de las entidades, sus relaciones y su papel dentro del flujo general del negocio.

---

## 🎯 2. Objetivo

Identificar y documentar los dominios funcionales del modelo de datos, estableciendo sus responsabilidades, entidades asociadas y relaciones clave, con el fin de facilitar la comprensión, mantenimiento y evolución del sistema.

---

## 🧪 3. Metodología de análisis

Para el desarrollo de este análisis se aplicaron los siguientes pasos:

- Revisión del script SQL (`CREATE TABLE`, `FOREIGN KEY`, restricciones).
- Identificación de agrupaciones lógicas de entidades.
- Clasificación de tablas según su función (catálogo, transaccional, núcleo).
- Análisis de relaciones entre entidades.
- Organización de dominios funcionales.

---

## 🧩 4. Identificación de dominios

---

### 🔹 4.1 Dominio: Geography and Reference Data

**Descripción:**  
Gestiona la información geográfica y datos base del sistema, siendo utilizado por múltiples dominios.

**Tablas asociadas:**
- time_zone
- continent
- country
- state_province
- city
- district
- address
- currency

**Relaciones clave:**
- Base para aerolíneas, aeropuertos, clientes y pagos.

---

### 🔹 4.2 Dominio: Airline

**Descripción:**  
Administra la información de las aerolíneas.

**Tablas asociadas:**
- airline

**Relaciones clave:**
- Relación con aeronaves, vuelos y clientes.

---

### 🔹 4.3 Dominio: Identity

**Descripción:**  
Gestiona la información personal de los individuos.

**Tablas asociadas:**
- person_type
- document_type
- contact_type
- person
- person_document
- person_contact

**Relaciones clave:**
- Base para clientes y usuarios del sistema.

---

### 🔹 4.4 Dominio: Security

**Descripción:**  
Gestiona autenticación y autorización.

**Tablas asociadas:**
- user_status
- security_role
- security_permission
- user_account
- user_role
- role_permission

**Relaciones clave:**
- Control de acceso al sistema.

---

### 🔹 4.5 Dominio: Customer and Loyalty

**Descripción:**  
Gestiona clientes y programas de fidelización.

**Tablas asociadas:**
- customer_category
- benefit_type
- loyalty_program
- loyalty_tier
- customer
- loyalty_account
- loyalty_account_tier
- miles_transaction
- customer_benefit

**Relaciones clave:**
- Relación con ventas y aerolíneas.

---

### 🔹 4.6 Dominio: Airport

**Descripción:**  
Gestiona la infraestructura aeroportuaria.

**Tablas asociadas:**
- airport
- terminal
- boarding_gate
- runway
- airport_regulation

**Relaciones clave:**
- Conectado con operaciones de vuelo.

---

### 🔹 4.7 Dominio: Aircraft

**Descripción:**  
Gestiona aeronaves y su configuración.

**Tablas asociadas:**
- aircraft_manufacturer
- aircraft_model
- cabin_class
- aircraft
- aircraft_cabin
- aircraft_seat
- maintenance_provider
- maintenance_type
- maintenance_event

**Relaciones clave:**
- Relación con vuelos y asignación de asientos.

---

### 🔹 4.8 Dominio: Flight Operations

**Descripción:**  
Gestiona la operación de vuelos.

**Tablas asociadas:**
- flight_status
- delay_reason_type
- flight
- flight_segment
- flight_delay

**Relaciones clave:**
- Núcleo operativo del sistema.

---

### 🔹 4.9 Dominio: Sales, Reservation and Ticketing

**Descripción:**  
Gestiona reservas, ventas y emisión de tiquetes.

**Tablas asociadas:**
- reservation_status
- sale_channel
- fare_class
- fare
- ticket_status
- reservation
- reservation_passenger
- sale
- ticket
- ticket_segment
- seat_assignment
- baggage

**Relaciones clave:**
- Conecta clientes, vuelos y pagos.

---

### 🔹 4.10 Dominio: Boarding

**Descripción:**  
Gestiona el proceso de abordaje.

**Tablas asociadas:**
- boarding_group
- check_in_status
- check_in
- boarding_pass
- boarding_validation

**Relaciones clave:**
- Relación con tickets y aeropuertos.

---

### 🔹 4.11 Dominio: Payment

**Descripción:**  
Gestiona pagos y transacciones.

**Tablas asociadas:**
- payment_status
- payment_method
- payment
- payment_transaction
- refund

**Relaciones clave:**
- Relación directa con ventas.

---

### 🔹 4.12 Dominio: Billing

**Descripción:**  
Gestiona facturación e impuestos.

**Tablas asociadas:**
- tax
- exchange_rate
- invoice_status
- invoice
- invoice_line

**Relaciones clave:**
- Relación con pagos y ventas.

---

## 🔗 5. Relación entre dominios

El sistema presenta un flujo lógico de negocio estructurado de la siguiente manera:

1. El dominio **Identity** registra personas.  
2. El dominio **Customer** gestiona clientes.  
3. El dominio **Sales** permite la creación de reservas y tickets.  
4. El dominio **Flight Operations** ejecuta los vuelos.  
5. El dominio **Boarding** gestiona el abordaje.  
6. El dominio **Payment** procesa los pagos.  
7. El dominio **Billing** genera la facturación.  

Este flujo evidencia una arquitectura orientada a servicios con alta cohesión y bajo acoplamiento entre dominios.

---

## ✅ 6. Conclusiones

- El modelo de datos presenta una estructura madura y bien organizada por dominios funcionales.  
- Existe una clara separación de responsabilidades entre los diferentes componentes del sistema.  
- Las relaciones entre dominios reflejan correctamente el flujo del negocio.  
- La implementación de claves UUID, restricciones e integridad referencial demuestra un enfoque profesional.  
- Este modelo permite escalabilidad, mantenibilidad y evolución controlada.  