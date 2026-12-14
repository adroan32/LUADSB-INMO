---
title: "Diseño"
layout: default
---

[← Volver al inicio](index.md)

# Entrega 3 · Diseño


---

## 1. Arquitectura del sistema

**Estilo arquitectónico elegido:** Arquitectura Cliente-Servidor en Tres Capas (Presentación, Lógica de Negocio y Acceso a Datos) estructurada bajo el patrón **MVT (Model-View-Template / MVC)**.

**Diagrama de arquitectura:**

## 1. Arquitectura del sistema

![Arquitectura del sistema](../imágenes/ARQUITECTURA%20DEL%20SISTEMA.jpeg)


## 2. Diagrama de clases

![Diagrama de clases](../imágenes/DIAGRAMA%20DE%20CLASES.jpeg)


## 3. Diagrama de despliegue

![Diagrama de despliegue](../imágenes/DIAGRAMA%20DE%20DESPLIEGUE.jpeg)


**Justificación (contexto real y Requisitos No Funcionales):**
La elección de una arquitectura monolítica modular en tres capas responde directamente a la realidad operativa de **AC Inversiones Cordillera** y a los requisitos no funcionales definidos en el Análisis[cite: 7]:

* **Volumen de datos y concurrencia real:** La empresa gestiona una cartera activa de entre 150 y 500 inmuebles/lotes y un flujo de 1.000 a 5.000 prospectos anuales, operados concurrentemente por un equipo de **5 a 15 usuarios** (asesores comerciales en campo y administradores en oficina). Este volumen no justifica la sobrecarga operativa ni los costos de red de una arquitectura de microservicios.
* **Infraestructura disponible y costo:** Permite desplegar todo el sistema en un único servidor VPS Linux de recursos moderados, optimizando costos de alojamiento y mantenimiento.
* **Integridad y consistencia (RNF-01):** Centralizar la lógica de negocio en una sola capa de servicios sobre PostgreSQL garantiza transacciones ACID estrictas, evitando condiciones de carrera cuando dos asesores intentan reservar el mismo lote simultáneamente.
* **Disponibilidad y rendimiento en campo (RNF-02):** El renderizado ligero en servidor combinado con vistas responsivas asegura tiempos de respuesta inferiores a 1,5 segundos incluso en conexiones móviles 4G durante visitas a terrenos en Caacupé y alrededores.
* **Seguridad y mantenibilidad (RNF-03 / RNF-04):** Aísla la base de datos en una red interna sin exposición pública y divide el código en módulos desacoplados (`propiedades`, `clientes`, `transacciones`, `seguimientos`).

---

## 2. Diagrama de clases de diseño

`[Insertar imagen: diagramas/clases-diseno.png]`

**Descripción, notación UML y trazabilidad con el Análisis:**
El diagrama de clases de diseño refina directamente las entidades conceptuales identificadas en el **Modelo de Dominio de la Entrega 2 (Análisis)** (`Agente`, `Cliente`, `Propiedad`, `Transaccion`, `Seguimiento`) incorporando tipos de datos explícitos, visibilidad UML (`-` privado, `+` público), firmas completas de métodos y clases técnicas de soporte (`Service Layer`, `Repository` y `ConexionBD`)[cite: 7]:

* **`Agente` (trazable a entidad de dominio *Agente*):** Gestiona autenticación y cartera asignada (`+ autenticar(email: String, password: String): boolean`, `+ obtenerCartera(): List<Cliente>`). Mantiene una asociación `1` a `0..*` con `Cliente` y `1` a `0..*` con `Transaccion`.
* **`Cliente` (trazable a entidad de dominio *Cliente*):** Modela prospectos e inversores (`+ actualizarEstado(nuevoEstado: String): boolean`, `+ obtenerHistorial(): List<Seguimiento>`). Se relaciona por composición/asociación `1` a `0..*` con `Seguimiento`.
* **`Propiedad` (trazable a entidad de dominio *Propiedad*):** Representa terrenos, casas o quintas (`+ cambiarEstado(nuevoEstado: String): boolean`, `+ validarDisponibilidad(): boolean`).
* **`Transaccion` (trazable a entidad de dominio *Transacción*):** Registra reservas y ventas (`+ registrarReserva(monto: Decimal, fechaVenc: Date): boolean`, `+ confirmarVenta(montoFinal: Decimal): boolean`, `+ cancelarReserva(motivo: String): boolean`).
* **`Seguimiento` (trazable a entidad de dominio *Seguimiento*):** Documenta llamadas y visitas (`+ programarActividad(fecha: DateTime, tipo: String): boolean`, `+ marcarCompletado(resumen: String): boolean`).
* **Clases de Servicio y Repositorio (`TransaccionService`, `PropiedadService`, `PropiedadRepository`, `TransaccionRepository`, `ConexionBD`):** Implementan la lógica transaccional y el acceso a datos desacoplados de los controladores web.

---

## 3. Diseño de base de datos

**Modelo entidad-relación / diagrama físico:**

`[Insertar imagen: diagramas/modelo-er.png]`

**Diccionario de datos (tablas principales):**

### Tabla: `agentes`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | SERIAL | PK | Identificador único del agente o administrador |
| nombre_completo | VARCHAR(120) | NOT NULL | Nombre y apellido del usuario |
| email | VARCHAR(150) | UNIQUE, NOT NULL | Correo electrónico corporativo para inicio de sesión |
| password_hash | VARCHAR(255) | NOT NULL | Contraseña cifrada (Argon2 / PBKDF2) |
| telefono | VARCHAR(30) | NOT NULL | Teléfono de contacto del asesor |
| rol | VARCHAR(20) | NOT NULL, CHECK (`ADMIN`, `AGENTE`) | Perfil de autorización dentro del CRM |
| activo | BOOLEAN | NOT NULL, DEFAULT TRUE | Estado de habilitación de la cuenta |
| creado_en | TIMESTAMP | NOT NULL, DEFAULT NOW() | Fecha y hora de creación del registro |

### Tabla: `clientes`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | SERIAL | PK | Identificador único del cliente o lead |
| agente_id | INTEGER | FK → `agentes(id)`, NOT NULL | Asesor asignado como responsable del cliente |
| nombre_completo | VARCHAR(120) | NOT NULL | Nombre completo del prospecto o comprador |
| documento_identidad | VARCHAR(30) | UNIQUE, NULL | Cédula de Identidad (CI) o RUC |
| telefono | VARCHAR(30) | NOT NULL | Número de teléfono / WhatsApp |
| email | VARCHAR(150) | NULL | Correo electrónico de contacto |
| origen_lead | VARCHAR(50) | NOT NULL | Canal de captación (`REDES`, `REFERIDO`, `WEB`, `CARTEL`) |
| estado_embudo | VARCHAR(30) | NOT NULL, DEFAULT 'NUEVO' | Etapa comercial (`NUEVO`, `CONTACTADO`, `VISITA`, `NEGOCIACION`, `CERRADO`) |
| presupuesto_max | NUMERIC(14,2) | NULL | Presupuesto estimado del cliente |
| creado_en | TIMESTAMP | NOT NULL, DEFAULT NOW() | Fecha de alta del cliente |

### Tabla: `propiedades`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | SERIAL | PK | Identificador único del inmueble o lote |
| codigo_interno | VARCHAR(30) | UNIQUE, NOT NULL | Código interno de inventario (ej. `CORD-L014`) |
| titulo | VARCHAR(150) | NOT NULL | Denominación comercial de la propiedad |
| tipo | VARCHAR(30) | NOT NULL | Tipo de inmueble (`TERRENO`, `CASA`, `QUINTA`, `LOCAL`) |
| ciudad | VARCHAR(80) | NOT NULL, DEFAULT 'Caacupé' | Ciudad o distrito de ubicación |
| barrio_fraccion | VARCHAR(100) | NOT NULL | Barrio, compañía o loteamiento |
| superficie_m2 | NUMERIC(10,2) | NOT NULL, CHECK (> 0) | Superficie total en metros cuadrados |
| precio | NUMERIC(14,2) | NOT NULL, CHECK (> 0) | Precio de lista establecido |
| moneda | VARCHAR(3) | NOT NULL, CHECK (`PYG`, `USD`) | Moneda de cotización |
| estado | VARCHAR(20) | NOT NULL, DEFAULT 'DISPONIBLE' | Estado operativo (`DISPONIBLE`, `RESERVADA`, `VENDIDA`) |
| descripcion | TEXT | NULL | Detalles técnicos, dimensiones y referencias |
| creado_en | TIMESTAMP | NOT NULL, DEFAULT NOW() | Fecha de registro en catálogo |

### Tabla: `transacciones`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | SERIAL | PK | Identificador único de la transacción |
| propiedad_id | INTEGER | FK → `propiedades(id)`, NOT NULL | Inmueble objeto de la reserva o venta |
| cliente_id | INTEGER | FK → `clientes(id)`, NOT NULL | Cliente titular de la operación |
| agente_id | INTEGER | FK → `agentes(id)`, NOT NULL | Agente que gestionó el cierre |
| tipo_operacion | VARCHAR(20) | NOT NULL, CHECK (`RESERVA`, `VENTA`) | Tipo de operación comercial |
| monto_operacion | NUMERIC(14,2) | NOT NULL, CHECK (>= 0) | Importe de la seña o precio final de venta |
| modalidad_pago | VARCHAR(30) | NOT NULL | Modalidad (`CONTADO`, `FINANCIADO_PROPIO`, `BANCO`) |
| fecha_operacion | DATE | NOT NULL, DEFAULT CURRENT_DATE | Fecha efectiva de la operación |
| fecha_vencimiento_reserva | DATE | NULL | Fecha límite de vigencia (obligatoria si `tipo_operacion = 'RESERVA'`) |
| observaciones | TEXT | NULL | Notas contractuales o condiciones especiales |

### Tabla: `seguimientos`

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | SERIAL | PK | Identificador único del seguimiento |
| cliente_id | INTEGER | FK → `clientes(id)`, NOT NULL | Cliente vinculado a la actividad |
| agente_id | INTEGER | FK → `agentes(id)`, NOT NULL | Agente responsable de la gestión |
| propiedad_id | INTEGER | FK → `propiedades(id)`, NULL | Propiedad consultada o visitada (opcional) |
| tipo_actividad | VARCHAR(30) | NOT NULL | Canal (`LLAMADA`, `WHATSAPP`, `VISITA_CAMPO`, `REUNION`) |
| resumen | TEXT | NOT NULL | Detalle de lo conversado o acordado |
| proxima_accion | TIMESTAMP | NULL | Fecha y hora agendada para el siguiente contacto |
| completado | BOOLEAN | NOT NULL, DEFAULT FALSE | Indica si la acción ya fue ejecutada |

**Nivel de normalización y coherencia con el dominio:**
El esquema alcanza la **Tercera Forma Normal (3FN)**:
1. **1FN:** Todos los atributos son atómicos y cada tabla posee una clave primaria (`id`) autoincremental.
2. **2FN:** No existen dependencias parciales, ya que las claves primarias son simples y todos los atributos no clave dependen íntegramente de ellas.
3. **3FN:** Se eliminaron dependencias transitivas separando los atributos descriptivos de `agentes`, `clientes` y `propiedades` en sus propias tablas y referenciándolos únicamente mediante claves foráneas (`agente_id`, `cliente_id`, `propiedad_id`).
4. **Coherencia terminológica:** Todos los nombres de tablas, columnas y estados (`DISPONIBLE`, `RESERVADA`, `VENDIDA`, `estado_embudo`, `origen_lead`) respetan exactamente el glosario de negocio y el modelo de dominio establecidos en la Entrega 2 (Análisis).

---

## 4. Diagramas de secuencia de diseño

Se presentan los diagramas técnicos correspondientes a los **tres casos de uso principales** definidos en el Análisis, respetando los objetos de diseño y las firmas de métodos del diagrama de clases:

### Flujo 1 (CU-01): Alta y Publicación de Propiedad — versión técnica

`[Insertar imagen: diagramas/secuencia-diseno-flujo1.png]`

1. `AgenteUI` envía `POST /propiedades/crear/` con los datos del inmueble al controlador `PropiedadController`.
2. `PropiedadController` valida sesión y permisos, e invoca `PropiedadService.registrarPropiedad(datos)`.
3. `PropiedadService` verifica unicidad de `codigo_interno` vía `PropiedadRepository.buscarPorCodigo(codigo)`.
4. `PropiedadRepository` ejecuta `INSERT INTO propiedades (...)` en `PostgreSQL`, retornando el objeto `Propiedad` creado con estado inicial `DISPONIBLE`.

### Flujo 2 (CU-02): Registro de Reserva de Propiedad — versión técnica

`[Insertar imagen: diagramas/secuencia-diseno-flujo2.png]`

1. `AgenteUI` envía `POST /transacciones/reservar/` al controlador `TransaccionController`.
2. `TransaccionController` valida el formulario e invoca `TransaccionService.crearReserva(propiedadId, clienteId, agenteId, monto, fechaVenc)`.
3. `TransaccionService` abre una transacción atómica (`BEGIN`) y llama a `PropiedadRepository.bloquearYVerificar(propiedadId)` (`SELECT ... FOR UPDATE` en `PostgreSQL`).
4. Si `Propiedad.validarDisponibilidad()` es verdadero:
   * Invoca `Propiedad.cambiarEstado("RESERVADA")` y persiste mediante `PropiedadRepository.actualizarEstado(propiedadId, "RESERVADA")`.
   * Invoca `Transaccion.registrarReserva(monto, fechaVenc)` y persiste vía `TransaccionRepository.guardar(transaccion)`.
   * Invoca `Cliente.actualizarEstado("NEGOCIACION")` y confirma con `COMMIT`.
5. Si no está disponible, ejecuta `ROLLBACK` y retorna error controlado a `AgenteUI`.

### Flujo 3 (CU-03): Confirmación de Venta y Cierre — versión técnica

`[Insertar imagen: diagramas/secuencia-diseno-flujo3.png]`

1. `AgenteUI` selecciona una propiedad reservada (o disponible) y envía `POST /transacciones/vender/` a `TransaccionController`.
2. `TransaccionController` invoca `TransaccionService.confirmarVenta(propiedadId, clienteId, agenteId, montoFinal, modalidadPago)`.
3. `TransaccionService` valida el estado actual mediante `PropiedadRepository.obtenerPorId(propiedadId)`, invoca `Transaccion.confirmarVenta(montoFinal)`, actualiza el estado del inmueble mediante `Propiedad.cambiarEstado("VENDIDA")` y actualiza el embudo del cliente mediante `Cliente.actualizarEstado("CERRADO")`.
4. `PostgreSQL` confirma la transacción (`COMMIT`) y `TransaccionController` devuelve la confirmación de cierre a `AgenteUI`.

---

## 5. Diseño de interfaz de usuario

**Pantallas principales — alta fidelidad:**

* **Pantalla 1 — Panel Principal (Dashboard Ejecutivo):** `diagramas/ui-pantalla1.png`
* **Pantalla 2 — Catálogo e Inventario de Propiedades / Lotes:** `diagramas/ui-pantalla2.png`
* **Pantalla 3 — Ficha 360° de Cliente y Seguimientos:** `diagramas/ui-pantalla3.png`
* **Pantalla 4 — Modal / Formulario de Reserva y Venta:** `diagramas/ui-pantalla4.png`

`[Insertar imagen: diagramas/ui-pantalla1.png]`

**Prototipo navegable (si aplica):** [Enlace al prototipo interactivo en Figma / GitHub Pages]

**Coherencia con el Análisis (Wireframes y Casos de Uso):**

| Pantalla Alta Fidelidad | Wireframe de Referencia (Entrega 2) | Caso de Uso Asociado | Coherencia de Datos y Flujo |
|---|---|---|---|
| **Dashboard Ejecutivo** | `WF-01` (Inicio) | `CU-05` Consultar métricas | Mantiene los 4 indicadores KPI superiores (Disponibles, Reservas, Leads nuevos, Ventas) y accesos directos a alta de propiedad/cliente. |
| **Catálogo de Propiedades** | `WF-02` (Listado inmuebles) | `CU-01` Gestionar propiedades | Conserva los filtros por ciudad, barrio/fracción, precio y estado (`DISPONIBLE`, `RESERVADA`, `VENDIDA`) con badges visuales. |
| **Ficha 360° del Cliente** | `WF-03` (Detalle cliente) | `CU-04` Registrar seguimiento | Respeta los campos del formulario de lead (`origen_lead`, `estado_embudo`, `presupuesto_max`) y la línea cronológica de actividades. |
| **Formulario de Reserva/Venta** | `WF-04` (Operación comercial) | `CU-02` y `CU-03` | Integra en un flujo de 2 pasos la selección de propiedad disponible, cliente y condiciones de pago/seña. |

---

## 6. Patrones de diseño aplicados

| Patrón | Clases / Componentes donde se aplica | Problema que resuelve y reflejo en el diseño |
|---|---|---|
| **MVT / MVC** | `PropiedadController`, `TransaccionController`, `Propiedad`, `Cliente`, plantillas HTML (`AgenteUI`) | Desacopla la interfaz de usuario de la lógica de control y de los modelos de datos. Se refleja explícitamente en las capas del **Diagrama de Arquitectura** y en los actores/objetos de los **Diagramas de Secuencia**. |
| **Service Layer** | `TransaccionService`, `PropiedadService` | Evita controladores sobrecargados encapsulando reglas de negocio complejas y transacciones atómicas multi-tabla. Reflejado como clases estereotipadas `<<service>>` en el **Diagrama de Clases**. |
| **Repository** | `PropiedadRepository`, `TransaccionRepository` | Aísla las consultas SQL y bloqueos de concurrencia (`FOR UPDATE`) sobre PostgreSQL respecto de la lógica de negocio. Reflejado como clases `<<repository>>` en el **Diagrama de Clases** y **Secuencia**. |
| **Singleton** | `ConexionBD` | Garantiza una única instancia administradora del pool de conexiones hacia PostgreSQL, evitando saturación de sockets ante múltiples peticiones. Reflejado en el **Diagrama de Clases** (`- instancia: ConexionBD`, `+ obtenerInstancia(): ConexionBD`). |

---

## 7. Diagrama de despliegue

`[Insertar imagen: diagramas/despliegue.png]`

**Descripción de nodos, artefactos y protocolos:**

* **Nodo `<<dispositivo>> Dispositivo Agente (Cliente)`:** Navegadores web modernos en PC de oficina y smartphones de campo. Ejecuta el artefacto de interfaz (`HTML5 / CSS3 / Bootstrap 5 / JS`). Se comunica con el servidor mediante **HTTPS (TLS 1.3) sobre Puerto 443**.
* **Nodo `<<servidor>> Servidor de Producción (Linux Ubuntu)`:**
  * **Artefacto `Nginx 1.24+` (`<<servidor web>>`):** Actúa como proxy inverso, gestiona certificados SSL/TLS y sirve archivos estáticos. Reenvía peticiones dinámicas al servidor de aplicaciones mediante **Proxy WSGI / Unix Socket (Puerto interno 8000)**.
  * **Artefacto `Python 3.12 + Django 5.1 + Gunicorn` (`<<servidor de aplicaciones>>`):** Ejecuta la aplicación `cordillera_crm.wsgi`, los servicios de negocio y el conector `psycopg3`.
* **Nodo `<<servidor de base de datos>> Servidor PostgreSQL`:** Ejecuta el motor **PostgreSQL 16** en red privada aislada. Recibe conexiones cifradas desde el servidor de aplicaciones mediante **TCP/IP (SSL) en Puerto 5432** y ejecuta copias de seguridad automáticas diarias (`pg_dump`).
* **Nodo `<<servicio cloud>> GitHub`:** Aloja el repositorio de código fuente, ejecuta integración continua (`GitHub Actions`) vía **Git / SSH** y publica la documentación en `GitHub Pages`.

---

## 8. Plan de pruebas

### Estrategia general de testing

| Tipo de prueba | Alcance | Herramientas previstas | Criterio de éxito |
|---|---|---|---|
| **Pruebas unitarias** | Validaciones de modelos (`Propiedad`, `Transaccion`, `Cliente`), reglas de cambio de estado y lógica de `TransaccionService` y `PropiedadService`. | `pytest`, `coverage.py` | Cobertura mínima de código del **75%** en la capa de servicios y modelos, con **0 fallos** en las pruebas ejecutadas. |
| **Pruebas de integración** | Comunicación entre controladores, repositorios, ORM y motor **PostgreSQL** real (restricciones `FK`, `UNIQUE`, `CHECK` y bloqueo transaccional en reservas concurrentes). | `pytest-django`, instancia aislada de `PostgreSQL 16` | El **100%** de los endpoints críticos responden con los códigos HTTP esperados (`200`, `201`, `400`, `409`) y se mantiene la integridad referencial. |
| **Pruebas de aceptación (UAT)** | Validación funcional de extremo a extremo de los casos de uso principales con escenarios reales de **AC Inversiones Cordillera**. | `Playwright` (automatización E2E) y planilla de validación UAT manual | El **100%** de los casos de prueba de aceptación (`CPA-01` a `CPA-04`) aprobados sin defectos bloqueantes ni críticos. |

### Casos de prueba de aceptación vinculados a Requisitos / Casos de Uso

| ID Prueba | Trazabilidad (`RF` / `CU`) | Escenario de prueba | Resultado esperado verificable |
|---|---|---|---|
| **CPA-01** | `RF-01` / `CU-01` | Un agente autenticado registra un terreno nuevo en Caacupé (`CORD-L050`, `360 m²`, `PYG 45.000.000`). | El sistema guarda el registro en PostgreSQL, asigna estado `DISPONIBLE` y lo muestra en el catálogo en menos de 2 segundos. |
| **CPA-02** | `RF-03` / `CU-02` | Un agente registra una reserva con seña de `PYG 5.000.000` sobre una propiedad `DISPONIBLE` para un cliente activo. | Se crea la transacción `RESERVA`, la propiedad pasa automáticamente a `RESERVADA` y el cliente pasa a `NEGOCIACION`. |
| **CPA-03** | `RF-03` / `RNF-01` | Dos asesores intentan reservar simultáneamente el mismo lote disponible (`CORD-L050`). | Solo la primera petición se confirma (`HTTP 201`); la segunda recibe alerta de propiedad no disponible (`HTTP 409`) sin duplicar registros. |
| **CPA-04** | `RF-04` / `CU-03` | Un agente confirma la venta definitiva de una propiedad previamente reservada. | Se registra la transacción `VENTA`, la propiedad cambia a `VENDIDA` (bloqueando nuevas reservas) y el cliente pasa a `CERRADO`. |

---

## 9. Stack tecnológico final

| Componente | Tecnología confirmada (con versión) | Cambios respecto a selección preliminar | Justificación final en relación al proyecto |
|---|---|---|---|
| **Lenguaje de programación** | **Python 3.12** | Sin cambios (confirmado desde Entrega 1). | Sintaxis limpia, alta productividad para el equipo y madurez comprobada para desarrollo web empresarial. |
| **Framework Backend** | **Django 5.1** | **Confirmado frente a FastAPI** (evaluado preliminarmente como alternativa ligera). | Se eligió Django 5.1 porque incluye ORM maduro, gestión nativa de usuarios/roles (`ADMIN`/`AGENTE`), migraciones automáticas y protección CSRF integrada, reduciendo tiempos de desarrollo. |
| **Motor de Base de Datos** | **PostgreSQL 16** | Sin cambios (confirmado desde Entrega 1). | Garantiza cumplimiento ACID estricto, bloqueos a nivel de fila (`SELECT FOR UPDATE`) para reservas concurrentes y soporte nativo en Django. |
| **Frontend** | **HTML5, CSS3, Bootstrap 5.3 y JavaScript (ES6)** | Se estandarizó **Bootstrap 5.3** en lugar de CSS puro preliminar. | Asegura diseño responsivo inmediato para uso en smartphones durante visitas a lotes en campo sin incrementar complejidad. |
| **Control de versiones y CI/CD** | **Git 2.45, GitHub, GitHub Actions y GitHub Pages** | Se incorporó **GitHub Actions** para ejecutar `pytest` automáticamente. | Facilita el trabajo colaborativo del equipo, automatiza la verificación de calidad en cada *push* y aloja la documentación técnica. |

---

[← Anterior: Análisis](analisis.md)
