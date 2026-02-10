# Documento de Requisitos del Sistema (DRS)
## Sistema ReciTlax - Plataforma de Incentivos Blockchain para Reciclaje

---

## Control de Versiones

| Versión | Fecha | Autor | Descripción |
|---------|-------|-------|-------------|
| 1.0 | 07/02/2025 | Lizeth Nallely López García | Creación inicial del documento |

---

## Información del Documento

**Proyecto:** ReciTlax - Sistema de Incentivos para Clasificación y Reciclaje de Residuos Sólidos Urbanos

**Cliente:** H. Ayuntamiento de Heroica Ciudad de Tlaxiaco, Oaxaca

**Versión:** 1.0

**Fecha:** 07 de Febrero de 2025

**Autor:** Lizeth Nallely López García

**Organización:** Independiente

**Estado:** En Diseño

**Clasificación:** Público

---

## Índice

1. [Introducción](#1-introducción)
   - 1.1 Propósito
   - 1.2 Alcance
   - 1.3 Definiciones, acrónimos y abreviaciones
   - 1.4 Referencias
   - 1.5 Visión general del documento

2. [Participantes en el proyecto](#2-participantes-en-el-proyecto)

3. [Descripción del sistema actual](#3-descripción-del-sistema-actual)

4. [Objetivos del sistema](#4-objetivos-del-sistema)

5. [Catálogo de requisitos del sistema](#5-catálogo-de-requisitos-del-sistema)
   - 5.1 Requisitos de almacenamiento de información
   - 5.2 Requisitos funcionales
   - 5.3 Requisitos no funcionales

6. [Matriz de rastreabilidad objetivos/requisitos](#6-matriz-de-rastreabilidad-objetivosrequisitos)

7. [Conflictos pendientes de resolución](#7-conflictos-pendientes-de-resolución)

8. [Glosario de términos](#8-glosario-de-términos)

---

## 1. Introducción

### 1.1 Propósito

El presente documento establece los requisitos funcionales y no funcionales del Sistema ReciTlax, una plataforma tecnológica basada en blockchain diseñada para incentivar la clasificación y reciclaje de residuos sólidos urbanos en la Heroica Ciudad de Tlaxiaco, Oaxaca.

El propósito de este sistema es:
- Promover la cultura de separación de residuos en origen
- Reducir la cantidad de basura enviada al relleno sanitario
- Mejorar las condiciones laborales de los trabajadores de recolección
- Generar valor económico mediante la recuperación de materiales reciclables
- Proporcionar transparencia y trazabilidad en el manejo de residuos
- Incentivar económicamente a los ciudadanos que participen activamente

Este documento está dirigido a:
- Equipo de desarrollo de software
- Dirección de Ecología del Municipio de Tlaxiaco
- Stakeholders del proyecto (ciudadanos, comercios, patrocinadores)
- Auditores y evaluadores del proyecto

### 1.2 Alcance

El Sistema ReciTlax abarcará las siguientes funcionalidades principales:

**Módulo Ciudadano (App Móvil):**
- Registro e identificación de usuarios
- Generación de código QR único por hogar
- Consulta de saldo de puntos en tiempo real
- Catálogo de recompensas y canje
- Sistema de notificaciones
- Historial de recolecciones
- Tutorial de clasificación de residuos
- Sistema de apelación de rechazos

**Módulo Recolector (App Móvil):**
- Autenticación de trabajadores de recolección
- Lista de hogares en ruta asignada
- Escaneo de QR y verificación de clasificación
- Estimación de peso/volumen de reciclables
- Registro de recolecciones en blockchain
- Interfaz simplificada para uso en campo

**Módulo Administrador Municipal (Web Dashboard):**
- Panel de control con métricas en tiempo real
- Gestión de usuarios, recolectores y comercios
- Configuración de parámetros del sistema
- Generación de reportes semanales
- Auditoría de transacciones
- Gestión de apelaciones ciudadanas
- Control de presupuesto de recompensas

**Módulo Punto de Acopio:**
- Registro de visitas de ciudadanos de zonas sin servicio
- Verificación de materiales entregados
- Asignación de puntos por material y peso
- Horarios de operación: Lunes a Viernes, 9:00-16:30 hrs

**Infraestructura Blockchain:**
- Smart contracts en Polygon para registro de transacciones
- Token ERC-20 "RecitCoin" para recompensas
- Registro inmutable de todas las operaciones
- Integración con exchanges para conversión a pesos mexicanos

**Limitaciones del alcance:**
- El sistema NO incluirá la gestión operativa del relleno sanitario
- NO incluirá el manejo logístico de transporte de residuos
- NO incluirá la gestión de nómina de personal de recolección
- La fase inicial NO contempla zonas rurales a más de 20 km del centro

### 1.3 Definiciones, Acrónimos y Abreviaciones

**Términos específicos del dominio:**

- **Clasificación en origen:** Separación de residuos en el hogar antes de su recolección
- **Recolector:** Trabajador municipal encargado de la recolección de residuos
- **Punto de acopio:** Centro de recepción voluntaria de materiales reciclables
- **Reciclable:** Material susceptible de ser procesado para su reutilización (PET, cartón, vidrio, aluminio)
- **Orgánico:** Residuo de origen biológico (restos de comida, jardín)
- **Inorgánico no reciclable:** Residuos que no pueden reciclarse (pañales, materiales mixtos)
- **Peligroso:** Residuos que requieren manejo especial (pilas, electrónicos, químicos)

**Acrónimos:**

- **DRS:** Documento de Requisitos del Sistema
- **ODS:** Objetivos de Desarrollo Sostenible
- **RSU:** Residuos Sólidos Urbanos
- **QR:** Quick Response (Código de respuesta rápida)
- **OCR:** Optical Character Recognition (Reconocimiento óptico de caracteres)
- **INE:** Instituto Nacional Electoral
- **CURP:** Clave Única de Registro de Población
- **API:** Application Programming Interface
- **ERC-20:** Estándar de token fungible en Ethereum
- **MVP:** Minimum Viable Product

**Abreviaciones:**

- **Kg:** Kilogramo
- **Ton:** Tonelada
- **Pts:** Puntos
- **MXN:** Pesos mexicanos
- **Admin:** Administrador
- **hrs:** Horas

### 1.4 Referencias

- IEEE Std 830-1998: Práctica recomendada para especificaciones de requisitos de software
- NOM-083-SEMARNAT-2003: Especificaciones de protección ambiental para sitios de disposición final de RSU
- Ley General para la Prevención y Gestión Integral de los Residuos (LGPGIR)
- Objetivos de Desarrollo Sostenible de la ONU (ODS 11, 12, 13)
- Ethereum ERC-20 Token Standard: https://eips.ethereum.org/EIPS/eip-20
- Polygon Documentation: https://docs.polygon.technology/
- Guía de Separación de Residuos SEMARNAT 2021

### 1.5 Visión General del Documento

Este documento está estructurado de la siguiente manera:

- **Sección 1 (Introducción):** Proporciona contexto general sobre el propósito, alcance y organización del documento.
- **Sección 2 (Participantes):** Identifica a todos los stakeholders del proyecto y sus roles específicos.
- **Sección 3 (Sistema Actual):** Describe la situación actual del manejo de residuos en Tlaxiaco antes de la implementación del sistema.
- **Sección 4 (Objetivos):** Define los objetivos específicos que el sistema debe cumplir, alineados con los ODS.
- **Sección 5 (Catálogo de Requisitos):** Detalla exhaustivamente todos los requisitos funcionales y no funcionales del sistema.
- **Sección 6 (Matriz de Rastreabilidad):** Vincula cada objetivo con los requisitos que lo satisfacen.
- **Sección 7 (Conflictos Pendientes):** Documenta aspectos que requieren decisiones adicionales antes de la implementación.
- **Sección 8 (Glosario):** Proporciona definiciones detalladas de términos técnicos y del dominio.

---

## 2. Participantes en el Proyecto

| Rol | Organización | Responsabilidades | Contacto |
|-----|--------------|-------------------|----------|
| **Cliente Principal** | H. Ayuntamiento de Tlaxiaco | Financiamiento, aprobación de requisitos, provisión de infraestructura | Presidencia Municipal |
| **Usuario Final Primario** | Ciudadanos de Tlaxiaco | Uso de app móvil, clasificación de residuos, retroalimentación | 40,123 habitantes |
| **Usuario Operativo** | Trabajadores de Recolección | Uso de app de recolector, verificación de clasificación | Dirección de Servicios Públicos |
| **Usuario Administrativo** | Dirección de Ecología Municipal | Gestión del sistema, configuración, reportes | Dirección de Ecología |
| **Patrocinadores** | Comercios locales aliados | Provisión de recompensas, financiamiento parcial | A definir en fase de alianzas |
| **Desarrollador** | Lizeth Nallely López García | Diseño, desarrollo, implementación, mantenimiento | Independiente |
| **Asesor Técnico Blockchain** | Consultor especializado | Arquitectura blockchain, smart contracts, auditoría | A contratar |
| **Asesor Ambiental** | Especialista en gestión de RSU | Metodología de clasificación, impacto ambiental | A definir |

**Stakeholders Secundarios:**
- SEMARNAT Oaxaca (posible fuente de financiamiento)
- Centros de reciclaje regionales (compradores de materiales)
- Población de zonas periféricas sin servicio
- Pepenadores informales (posible incorporación al sistema)
- ONGs ambientales locales

---

## 3. Descripción del Sistema Actual

### 3.1 Situación Actual del Manejo de Residuos en Tlaxiaco

**Contexto Municipal:**
- **Población:** 40,123 habitantes (censo 2020)
- **Ubicación:** Región Mixteca, Oaxaca
- **Problemática sanitaria:** 44.05% de viviendas sin drenaje

**Servicio de Recolección:**
- El H. Ayuntamiento opera camiones recolectores que cubren únicamente zonas céntricas (barrios y colonias del área urbana)
- **Frecuencia:** 1 vez por semana por colonia, en horarios y días específicos (ejemplo: miércoles 7:00-8:00 am)
- **Cobertura:** Aproximadamente 60% de la población urbana tiene acceso al servicio
- Zonas periféricas (15+ minutos del centro) carecen de servicio regular

**Modelo de Cobro:**
- Sistema de pago directo al chofer del camión
- Monto variable: $10-50 pesos por recolección, dependiendo de la cantidad de basura
- Sin recibo oficial ni registro formal de pagos
- **Consecuencia de no pago:** Basura no es recogida

**Prácticas Ciudadanas Actuales:**
- Basura se entrega mezclada (orgánicos + inorgánicos + reciclables)
- Cero separación en origen
- No existe cultura de reciclaje
- Desconocimiento sobre tipos de materiales reciclables
- Sin incentivos para clasificar correctamente

**Problemáticas Identificadas:**

**1. Ambientales:**
- Basura quemada en zonas sin servicio (emisiones tóxicas)
- Residuos arrojados en ríos (contaminación de cuerpos de agua)
- 100% de residuos mezclados van a relleno sanitario
- Oportunidad de reciclaje desaprovechada (potencial de 20-30% de reciclables)
- Generación de metano por descomposición de orgánicos mezclados

**2. Económicas:**
- Valor económico de reciclables perdido (~$1.5M-2M MXN/año estimado)
- Costos de disposición final elevados
- Sin generación de ingresos por venta de materiales
- Ciudadanos pagan servicio sin recibir incentivos por buenas prácticas

**3. Sociales:**
- Trabajadores de recolección expuestos a materiales peligrosos
- Condiciones laborales riesgosas (cortaduras, infecciones)
- Pepenadores informales trabajan sin protección
- Inequidad: zonas periféricas sin servicio
- Falta de transparencia en cobros

**4. Institucionales:**
- Sin registros digitales de recolección
- Imposibilidad de medir indicadores ambientales
- Sin datos para planificación de rutas óptimas
- Falta de herramientas para educación ambiental

### 3.2 Datos de Mercado de Reciclaje

**Precios de Materiales Reciclables en México (2024):**
- **PET:** $4.50-5.00/kg
- **Aluminio:** $22/kg
- **Cartón:** $0.47/kg (equivalente a ~$2/kg con variación regional)
- **Vidrio:** $0.10/kg

**Estadísticas Nacionales:**
- Solo el 12% del vidrio generado en México se recicla
- Se generan 2.5 millones de toneladas anuales de vidrio
- Oportunidad económica significativa desaprovechada

### 3.3 Flujo Actual de Residuos
```
HOGAR
  ↓ (basura mezclada)
BOLSA/CONTENEDOR ÚNICO
  ↓
CAMIÓN RECOLECTOR (cobro $10-50)
  ↓
RELLENO SANITARIO
  ↓
DISPOSICIÓN FINAL / ALGUNOS MATERIALES RECUPERADOS POR PEPENADORES
```

---

## 4. Objetivos del Sistema

### 4.1 Objetivo General

Implementar una plataforma tecnológica basada en blockchain que incentive económicamente a los ciudadanos de Tlaxiaco para clasificar correctamente sus residuos sólidos urbanos, generando beneficios ambientales, económicos y sociales medibles y alineados con los Objetivos de Desarrollo Sostenible 11, 12 y 13.

### 4.2 Objetivos Específicos

| OBJ-ID | Nombre Descriptivo | Descripción | Importancia | Urgencia | Estado | Estabilidad |
|--------|-------------------|-------------|-------------|----------|--------|-------------|
| **OBJ-001** | Incrementar el reciclaje | Lograr que al menos el 20% de los residuos generados sean recuperados para reciclaje en el primer año de operación | Alta | Alta | Propuesto | Alta |
| **OBJ-002** | Reducir contaminación ambiental | Disminuir en 30% la incidencia de quema de basura y disposición en ríos en zonas periféricas | Alta | Alta | Propuesto | Alta |
| **OBJ-003** | Generar ingresos por reciclables | Generar al menos $1,100,000 MXN anuales por venta de materiales reciclables | Alta | Media | Propuesto | Media |
| **OBJ-004** | Incentivar económicamente a ciudadanos | Que el hogar promedio participante obtenga al menos $100 pesos mensuales en recompensas | Alta | Alta | Propuesto | Alta |
| **OBJ-005** | Mejorar condiciones laborales de recolectores | Reducir en 40% los incidentes de cortaduras e infecciones por contacto con basura mixta | Media | Media | Propuesto | Media |
| **OBJ-006** | Aumentar participación ciudadana | Lograr que al menos 4,000 hogares (10% del total) estén registrados y activos en 12 meses | Alta | Alta | Propuesto | Alta |
| **OBJ-007** | Garantizar transparencia en el sistema | 100% de transacciones de puntos registradas inmutablemente en blockchain | Alta | Media | Propuesto | Alta |
| **OBJ-008** | Educar sobre clasificación de residuos | Lograr que el 80% de los usuarios registrados completen el tutorial de clasificación | Media | Baja | Propuesto | Media |
| **OBJ-009** | Ampliar cobertura del servicio | Establecer al menos 2 puntos de acopio para zonas sin recolección domiciliaria | Media | Media | Propuesto | Media |
| **OBJ-010** | Generar datos para toma de decisiones | Producir reportes semanales automatizados con indicadores clave para el municipio | Media | Baja | Propuesto | Alta |

**Indicadores de Éxito por Objetivo:**

| Objetivo | Indicador | Meta Año 1 | ODS Relacionado |
|----------|-----------|------------|-----------------|
| OBJ-001 | Toneladas recicladas / Total generado | 20% | ODS 12 |
| OBJ-002 | Reportes de tiraderos clandestinos | -30% | ODS 11, 13 |
| OBJ-003 | Ingresos MXN por materiales | $1.1M+ | ODS 8 |
| OBJ-004 | Promedio RecitCoins/hogar/mes | $100+ | ODS 10 |
| OBJ-005 | Incidentes laborales | -40% | ODS 8 |
| OBJ-006 | Hogares activos | 4,000 | ODS 11 |
| OBJ-007 | Transacciones on-chain / Total | 100% | ODS 16 |
| OBJ-008 | Usuarios que completaron tutorial | 80% | ODS 4 |
| OBJ-009 | Puntos de acopio operativos | 2 | ODS 10 |
| OBJ-010 | Reportes generados exitosamente | 100% | ODS 16 |

---

## 5. Catálogo de Requisitos del Sistema

### 5.1 Requisitos de Almacenamiento de Información

| RI-ID | Nombre Descriptivo | Descripción | Datos Específicos | Intervalo Temporal | Importancia | Estado |
|-------|-------------------|-------------|-------------------|-------------------|-------------|--------|
| **RI-001** | Usuario Ciudadano | Información de ciudadanos registrados en el sistema | CURP, nombre, dirección, teléfono, wallet_address, fecha_registro, status | Presente | Alta | Propuesto |
| **RI-002** | Usuario Recolector | Información de trabajadores de recolección | id_empleado, nombre, zona_asignada, wallet_address, status | Presente | Alta | Propuesto |
| **RI-003** | Usuario Admin | Información de administradores municipales | id_admin, nombre, nivel_acceso, email, fecha_alta | Presente | Alta | Propuesto |
| **RI-004** | Documento INE | Fotos de identificaciones oficiales para verificación | usuario_id, foto_frontal, foto_trasera, fecha_verificacion, status_verificacion | Pasado y Presente | Alta | Propuesto |
| **RI-005** | Hogar/Domicilio | Información de viviendas registradas | direccion_completa, colonia, codigo_postal, coordenadas_gps, qr_code_unico, usuario_propietario_id | Presente | Alta | Propuesto |
| **RI-006** | Recolección | Registro de cada evento de recolección | id_recoleccion, hogar_id, recolector_id, fecha_hora, clasificacion_correcta, peso_estimado_reciclables, txn_hash_blockchain | Presente | Alta | Propuesto |
| **RI-007** | Transacción Puntos | Movimientos de RecitCoins entre wallets | id_transaccion, usuario_id, tipo_operacion, cantidad_puntos, razon, txn_hash, timestamp | Presente | Alta | Propuesto |
| **RI-008** | Recompensa | Catálogo de items canjeables por puntos | id_recompensa, nombre, descripcion, costo_puntos, tipo, comercio_proveedor, stock_disponible, vigencia | Presente | Alta | Propuesto |
| **RI-009** | Canje | Registro de canjes realizados por usuarios | id_canje, usuario_id, recompensa_id, cantidad_puntos, fecha_canje, status_entrega, comprobante | Presente | Alta | Propuesto |
| **RI-010** | Apelación | Solicitudes de revisión de rechazos | id_apelacion, recoleccion_id, usuario_id, motivo, evidencia_foto, status, resolucion, fecha_resolucion | Presente | Media | Propuesto |
| **RI-011** | Reporte Ciudadano | Denuncias de fraude o problemas del sistema | id_reporte, usuario_reportante, usuario_reportado, tipo_reporte, descripcion, evidencia, status | Presente | Media | Propuesto |
| **RI-012** | Comercio Aliado | Negocios que ofrecen recompensas | id_comercio, nombre, direccion, tipo_negocio, contacto, recompensas_ofrecidas | Presente | Media | Propuesto |
| **RI-013** | Punto de Acopio | Centros de recepción de reciclables | id_punto, nombre, direccion, horario, encargado_id, materiales_aceptados | Presente | Media | Propuesto |
| **RI-014** | Visita Punto Acopio | Registro de entregas en puntos de acopio | id_visita, punto_id, usuario_id, fecha_hora, materiales_entregados, peso_kg, puntos_otorgados, txn_hash | Presente | Media | Propuesto |
| **RI-015** | Notificación | Alertas enviadas a usuarios | id_notificacion, usuario_destino, tipo, mensaje, fecha_envio, fecha_lectura, canal | Presente | Media | Propuesto |
| **RI-016** | Tutorial Progress | Avance en tutorial educativo | usuario_id, modulo_completado, fecha_completado, puntuacion | Presente | Baja | Propuesto |
| **RI-017** | Material Reciclable | Catálogo de tipos de reciclables aceptados | id_material, nombre, categoria, puntos_por_kg, precio_venta_kg, instrucciones_clasificacion | Presente | Media | Propuesto |

**Consideraciones de Persistencia:**
- **Base de Datos Off-Chain (PostgreSQL):** Datos personales encriptados, información operativa, retención según LGPDP
- **Blockchain On-Chain (Polygon):** Hash de transacciones críticas, saldos de tokens, registro inmutable
- **Almacenamiento IPFS/Cloudinary:** Fotos de INE encriptadas, evidencias, material educativo

---

### 5.2 Requisitos Funcionales

#### 5.2.1 Resumen de Requisitos Funcionales

| RF-ID | Nombre Descriptivo | Módulo | Prioridad | Estado |
|-------|-------------------|--------|-----------|--------|
| **RF-001** | Registrarse en el sistema | Ciudadano | Alta | Propuesto |
| **RF-002** | Verificar identidad con INE y CURP | Ciudadano | Alta | Propuesto |
| **RF-003** | Iniciar sesión | Ciudadano | Alta | Propuesto |
| **RF-004** | Visualizar código QR del hogar | Ciudadano | Alta | Propuesto |
| **RF-005** | Consultar saldo de RecitCoins | Ciudadano | Alta | Propuesto |
| **RF-006** | Ver historial de recolecciones | Ciudadano | Media | Propuesto |
| **RF-007** | Acceder a tutorial de clasificación | Ciudadano | Alta | Propuesto |
| **RF-008** | Explorar catálogo de recompensas | Ciudadano | Alta | Propuesto |
| **RF-009** | Canjear puntos por recompensa | Ciudadano | Alta | Propuesto |
| **RF-010** | Transferir puntos entre familiares | Ciudadano | Media | Propuesto |
| **RF-011** | Presentar apelación por rechazo | Ciudadano | Alta | Propuesto |
| **RF-012** | Reportar fraude o irregularidad | Ciudadano | Media | Propuesto |
| **RF-013** | Recibir notificaciones push | Ciudadano | Alta | Propuesto |
| **RF-014** | Ver ranking comunitario | Ciudadano | Baja | Propuesto |
| **RF-015** | Autenticarse en app recolector | Recolector | Alta | Propuesto |
| **RF-016** | Ver lista de hogares en ruta asignada | Recolector | Alta | Propuesto |
| **RF-017** | Escanear código QR del hogar | Recolector | Alta | Propuesto |
| **RF-018** | Verificar clasificación de residuos | Recolector | Alta | Propuesto |
| **RF-019** | Registrar recolección exitosa | Recolector | Alta | Propuesto |
| **RF-020** | Rechazar recolección mal clasificada | Recolector | Alta | Propuesto |
| **RF-021** | Estimar peso de reciclables | Recolector | Media | Propuesto |
| **RF-022** | Ver eficiencia de ruta | Recolector | Baja | Propuesto |
| **RF-023** | Autenticarse en dashboard municipal | Administrador | Alta | Propuesto |
| **RF-024** | Visualizar métricas en tiempo real | Administrador | Alta | Propuesto |
| **RF-025** | Generar reporte semanal | Administrador | Alta | Propuesto |
| **RF-026** | Gestionar usuarios ciudadanos | Administrador | Alta | Propuesto |
| **RF-027** | Gestionar usuarios recolectores | Administrador | Alta | Propuesto |
| **RF-028** | Gestionar comercios aliados | Administrador | Media | Propuesto |
| **RF-029** | Configurar parámetros del sistema | Administrador | Alta | Propuesto |
| **RF-030** | Resolver apelaciones | Administrador | Alta | Propuesto |
| **RF-031** | Auditar transacciones blockchain | Administrador | Media | Propuesto |
| **RF-032** | Gestionar presupuesto de recompensas | Administrador | Alta | Propuesto |
| **RF-033** | Registrar visita de ciudadano | Punto Acopio | Alta | Propuesto |
| **RF-034** | Escanear QR de ciudadano | Punto Acopio | Alta | Propuesto |
| **RF-035** | Registrar materiales entregados | Punto Acopio | Alta | Propuesto |
| **RF-036** | Pesar materiales reciclables | Punto Acopio | Alta | Propuesto |
| **RF-037** | Asignar puntos por material entregado | Punto Acopio | Alta | Propuesto |
| **RF-038** | Ver stock acumulado de reciclables | Punto Acopio | Media | Propuesto |
| **RF-039** | Registrar transacción en blockchain | Sistema | Alta | Propuesto |
| **RF-040** | Validar saldo antes de canje | Sistema | Alta | Propuesto |

> **Nota:** Los casos de uso detallados de los 15 requisitos funcionales más importantes se encuentran en el documento [REQUISITOS-FUNCIONALES-DETALLADOS.md](REQUISITOS-FUNCIONALES-DETALLADOS.md)

#### 5.2.2 Diagramas de Casos de Uso

**Diagrama 1: Módulo Ciudadano**
```mermaid
graph LR
    Ciudadano((Ciudadano))
    
    subgraph Autenticación
        A1[RF-001: Registrarse]
        A2[RF-002: Verificar INE]
        A3[RF-003: Iniciar sesión]
        A1 -.->|include| A2
    end
    
    subgraph Consultas
        C1[RF-004: Ver QR]
        C2[RF-005: Consultar saldo]
        C3[RF-006: Ver historial]
        C4[RF-007: Tutorial]
        C5[RF-014: Ranking]
    end
    
    subgraph Transacciones
        T1[RF-008: Catálogo]
        T2[RF-009: Canjear]
        T3[RF-010: Transferir]
        T1 -.->|extend| T2
    end
    
    subgraph Reportes
        R1[RF-011: Apelar]
        R2[RF-012: Reportar fraude]
        R3[RF-013: Notificaciones]
    end
    
    Ciudadano --> Autenticación
    Ciudadano --> Consultas
    Ciudadano --> Transacciones
    Ciudadano --> Reportes
    
    style Ciudadano fill:#4A7C9C,stroke:#2C5F7F,stroke-width:3px,color:#fff
```

**Diagrama 2: Módulo Recolector**
```mermaid
graph TD
    Recolector((Recolector))
    
    Recolector --> RF015[RF-015: Autenticarse<br/>en app recolector]
    Recolector --> RF016[RF-016: Ver lista de hogares<br/>en ruta asignada]
    Recolector --> RF017[RF-017: Escanear código<br/>QR del hogar]
    Recolector --> RF022[RF-022: Ver eficiencia<br/>de ruta]
    
    RF017 -.->|include| RF018[RF-018: Verificar<br/>clasificación de residuos]
    RF018 --> RF019[RF-019: Registrar<br/>recolección exitosa]
    RF018 --> RF020[RF-020: Rechazar<br/>mal clasificada]
    RF019 -.->|include| RF021[RF-021: Estimar peso<br/>de reciclables]
    RF020 -.->|include| RF021
    
    style Recolector fill:#F57F17,stroke:#E65100,stroke-width:3px,color:#fff
    style RF019 fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
    style RF020 fill:#FFCDD2,stroke:#C62828,stroke-width:2px
```

**Diagrama 3: Módulo Administrador Municipal**
```mermaid
graph LR
    Admin((Administrador<br/>Municipal))
    
    subgraph AutenticacionMonitoreo[Autenticación y Monitoreo]
        AM1[RF-023: Autenticarse<br/>en dashboard]
        AM2[RF-024: Visualizar<br/>métricas en tiempo real]
        AM3[RF-025: Generar<br/>reporte semanal]
    end
    
    subgraph GestionUsuarios[Gestión de Usuarios]
        GU1[RF-026: Gestionar<br/>usuarios ciudadanos]
        GU2[RF-027: Gestionar<br/>usuarios recolectores]
        GU3[RF-028: Gestionar<br/>comercios aliados]
    end
    
    subgraph ConfiguracionControl[Configuración y Control]
        CC1[RF-029: Configurar<br/>parámetros del sistema]
        CC2[RF-030: Resolver<br/>apelaciones]
        CC3[RF-032: Gestionar<br/>presupuesto recompensas]
    end
    
    subgraph AuditoriaBlockchain[Auditoría]
        AU1[RF-031: Auditar<br/>transacciones blockchain]
    end
    
    Admin --> AutenticacionMonitoreo
    Admin --> GestionUsuarios
    Admin --> ConfiguracionControl
    Admin --> AuditoriaBlockchain
    
    style Admin fill:#6A1B9A,stroke:#4A148C,stroke-width:3px,color:#fff
    style AM1 fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    style AM2 fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    style AM3 fill:#E3F2FD,stroke:#1976D2,stroke-width:2px
    style GU1 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    style GU2 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    style GU3 fill:#FFF3E0,stroke:#F57C00,stroke-width:2px
    style CC1 fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px
    style CC2 fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px
    style CC3 fill:#F3E5F5,stroke:#6A1B9A,stroke-width:2px
    style AU1 fill:#E8F5E9,stroke:#388E3C,stroke-width:2px
```

**Diagrama 4: Módulo Punto de Acopio**
```mermaid
graph TD
    Encargado((Encargado<br/>Punto Acopio))
    
    Encargado --> RF033[RF-033: Registrar<br/>visita de ciudadano]
    Encargado --> RF038[RF-038: Ver stock<br/>acumulado]
    
    RF033 -.->|include| RF034[RF-034: Escanear QR<br/>de ciudadano]
    RF034 --> RF035[RF-035: Registrar<br/>materiales entregados]
    RF035 -.->|include| RF036[RF-036: Pesar<br/>materiales reciclables]
    RF036 -.->|include| RF037[RF-037: Asignar puntos<br/>por material]
    
    style Encargado fill:#01579B,stroke:#0277BD,stroke-width:3px,color:#fff
    style RF037 fill:#C8E6C9,stroke:#2E7D32,stroke-width:2px
```

#### 5.2.3 Diagramas de Secuencia

**Secuencia 1: Registro de Usuario**
```mermaid
sequenceDiagram
    participant C as Ciudadano
    participant A as App Móvil
    participant B as Backend API
    participant O as Servicio OCR
    participant D as Base Datos
    participant BC as Blockchain
    participant AD as Administrador
    
    C->>A: Abrir app y seleccionar "Registrarse"
    A->>C: Mostrar formulario
    C->>A: Ingresar CURP y datos
    C->>A: Tomar foto INE
    A->>B: Enviar datos + fotos INE
    B->>O: Solicitar extracción OCR
    O-->>B: Devolver datos extraídos
    B->>B: Validar CURP vs datos OCR
    B->>C: Enviar código SMS
    C->>A: Ingresar código de 6 dígitos
    A->>B: Verificar código
    B->>BC: Generar wallet blockchain
    BC-->>B: Retornar dirección wallet
    B->>D: Guardar usuario (status: Pendiente)
    B->>AD: Notificar nuevo registro
    B->>A: Confirmación de registro
    A->>C: "Registro exitoso. Verificación en 24h"
    
    Note over AD: Revisión manual
    AD->>B: Aprobar usuario
    B->>D: Actualizar status a "Activo"
    B->>BC: Transferir 20 pts bienvenida
    BC-->>B: Confirmación de transacción
    B->>A: Push notification
    A->>C: "¡Cuenta activada! 20 pts recibidos"
```

**Secuencia 2: Proceso de Recolección**
```mermaid
sequenceDiagram
    participant R as Recolector
    participant AR as App Recolector
    participant B as Backend API
    participant D as Base Datos
    participant BC as Blockchain
    participant C as Ciudadano
    participant AC as App Ciudadano
    
    R->>AR: Llegar a hogar y abrir app
    C->>R: Mostrar QR en pantalla
    R->>AR: Escanear QR del hogar
    AR->>B: Decodificar QR
    B->>D: Consultar datos del hogar
    D-->>B: Retornar info ciudadano
    B-->>AR: Mostrar nombre y dirección
    
    Note over R: Inspeccionar basura
    
    alt Clasificación correcta
        R->>AR: Marcar "Correcta" + estimar peso
        AR->>B: Registrar recolección exitosa
        B->>B: Calcular puntos (10 + peso×2)
        B->>D: Guardar registro
        B->>BC: Transferir puntos
        BC-->>B: Hash confirmado
        B->>AC: Push notification
        AC->>C: "¡Ganaste puntos! 🎉"
    else Clasificación incorrecta
        R->>AR: Marcar "Incorrecta" + foto
        AR->>B: Registrar rechazo
        B->>D: Guardar rechazo
        B->>BC: Registrar evento (sin puntos)
        B->>AC: Push notification
        AC->>C: "Basura rechazada. Puedes apelar"
    end
```

---

### 5.3 Requisitos No Funcionales

| RNF-ID | Nombre Descriptivo | Descripción | Importancia | Urgencia | Estado | Estabilidad |
|--------|-------------------|-------------|-------------|----------|--------|-------------|
| **RNF-001** | Tiempo de respuesta de la aplicación | La app móvil debe responder a interacciones en ≤3 segundos (carga inicial), ≤1 segundo (consulta saldo), ≤0.5 segundos (navegación) | Alta | Alta | Propuesto | Alta |
| **RNF-002** | Capacidad de transacciones blockchain | Soportar mínimo 100 transacciones/minuto con confirmación ≤30 segundos | Alta | Alta | Propuesto | Alta |
| **RNF-003** | Tiempo de generación de reportes | Reportes semanales en ≤10 segundos, gráficas en ≤3 segundos | Media | Media | Propuesto | Media |
| **RNF-004** | Usuarios concurrentes | Soportar 5,000 usuarios sin degradación, escalable a 50,000 | Alta | Alta | Propuesto | Alta |
| **RNF-005** | Almacenamiento eficiente | Diseño normalizado, particionamiento de tablas >1M registros, archivado automático >2 años | Media | Media | Propuesto | Alta |
| **RNF-006** | Uptime del sistema | Disponibilidad ≥99.5% mensual (máximo 3.6 horas downtime/mes) | Alta | Alta | Propuesto | Alta |
| **RNF-007** | Recuperación ante fallos | Backups diarios automáticos, RTO ≤4 horas, RPO ≤1 hora | Alta | Alta | Propuesto | Alta |
| **RNF-008** | Encriptación de datos sensibles | Datos en tránsito: TLS 1.3, datos en reposo: AES-256, contraseñas: bcrypt (cost ≥12) | Alta | Alta | Propuesto | Alta |
| **RNF-009** | Autenticación segura | JWT con expiración 30 días, 2FA obligatorio para admins, bloqueo tras 5 intentos fallidos | Alta | Alta | Propuesto | Alta |
| **RNF-010** | Auditoría de seguridad | Logs inmutables de acciones de admin, registro con IP/timestamp, alertas de actividad sospechosa | Media | Media | Propuesto | Alta |
| **RNF-011** | Protección de smart contracts | Auditoría por firma especializada, uso de OpenZeppelin, testing ≥95% cobertura | Alta | Alta | Propuesto | Alta |
| **RNF-012** | Interfaz intuitiva | Usuario promedio completa registro en ≤5 minutos, encuentra función en ≤3 clics | Alta | Alta | Propuesto | Alta |
| **RNF-013** | Accesibilidad | Fuente ajustable, contraste WCAG AA, compatibilidad con lectores de pantalla, botones ≥44×44px | Media | Media | Propuesto | Media |
| **RNF-014** | Soporte multiidioma | Español obligatorio, Mixteco/Zapoteco en fase 2, cambio sin reinicio | Baja | Baja | Propuesto | Media |
| **RNF-015** | Compatibilidad móvil | Android ≥8.0, iOS ≥13, resoluciones desde 320×480, funciona con 2GB RAM | Alta | Alta | Propuesto | Alta |
| **RNF-016** | Compatibilidad navegadores | Chrome 90+, Firefox 88+, Safari 14+, Edge 90+, sin plugins adicionales | Alta | Alta | Propuesto | Alta |
| **RNF-017** | Código documentado | Comentarios en funciones complejas, README por módulo, diagramas actualizados | Media | Baja | Propuesto | Alta |
| **RNF-018** | Modularidad | Arquitectura modular, APIs RESTful, separación frontend/backend/blockchain | Media | Media | Propuesto | Alta |
| **RNF-019** | Protección de datos personales | Cumplimiento LFPDPPP, aviso de privacidad aceptado, derecho al olvido implementado | Alta | Alta | Propuesto | Alta |
| **RNF-020** | Cumplimiento ambiental | Cálculo CO2 según metodología IPCC, factores de conversión documentados | Media | Baja | Propuesto | Alta |
| **RNF-021** | Modo offline limitado | Ver saldo/QR/tutorial sin conexión, sincronización automática al recuperar red | Baja | Baja | Propuesto | Media |
| **RNF-022** | Notificaciones confiables | Tasa de entrega ≥95%, latencia ≤30 segundos, reintentos automáticos | Alta | Alta | Propuesto | Alta |
| **RNF-023** | Logs completos | Logs de errores con stack trace, retención 90 días, búsqueda eficiente | Media | Media | Propuesto | Alta |

---

## 6. Matriz de Rastreabilidad Objetivos/Requisitos

| Objetivo | Requisitos Funcionales | Requisitos No Funcionales |
|----------|------------------------|---------------------------|
| **OBJ-001:** Incrementar reciclaje | RF-007, RF-017, RF-018, RF-019, RF-021, RF-035, RF-036, RF-037 | RNF-002, RNF-022 |
| **OBJ-002:** Reducir contaminación | RF-007, RF-013, RF-033, RF-034, RF-035 | RNF-012, RNF-013 |
| **OBJ-003:** Generar ingresos | RF-019, RF-021, RF-024, RF-025, RF-036, RF-037 | RNF-003, RNF-020 |
| **OBJ-004:** Incentivar ciudadanos | RF-005, RF-008, RF-009, RF-010, RF-019, RF-037 | RNF-001, RNF-002 |
| **OBJ-005:** Mejorar condiciones laborales | RF-018, RF-019, RF-020, RF-022, RF-027 | RNF-012 |
| **OBJ-006:** Participación ciudadana | RF-001, RF-002, RF-003, RF-007, RF-014 | RNF-012, RNF-013 |
| **OBJ-007:** Transparencia | RF-031, RF-039, RF-040 | RNF-008, RNF-010, RNF-011 |
| **OBJ-008:** Educar clasificación | RF-007 | RNF-012, RNF-014 |
| **OBJ-009:** Ampliar cobertura | RF-033, RF-034, RF-035, RF-036, RF-037, RF-038 | RNF-004 |
| **OBJ-010:** Generar datos | RF-024, RF-025, RF-031 | RNF-003, RNF-023 |

---

## 7. Conflictos Pendientes de Resolución

| CFL-ID | Nombre Descriptivo | Descripción | Alternativas | Importancia | Urgencia | Estado |
|--------|-------------------|-------------|--------------|-------------|----------|--------|
| **CFL-001** | Priorización de desarrollo móvil | ¿Desarrollar primero Android o ambos simultáneamente? | A) Solo Android (80% usuarios)<br>B) Ambos con React Native | Alta | Alta | Pendiente |
| **CFL-002** | Método de verificación OCR | ¿OCR automático o solo manual? | A) OCR + revisión manual<br>B) Solo manual<br>C) OCR con threshold alto | Media | Alta | Pendiente |
| **CFL-003** | Uso de báscula en recolección | ¿Obligatoria o estimación visual? | A) Solo estimación<br>B) Báscula portable<br>C) Híbrido según material | Media | Media | Pendiente |
| **CFL-004** | Blockchain pública vs privada | ¿Polygon público o consorcio privado? | A) Polygon público (más transparencia)<br>B) Red privada Polygon (más control) | Alta | Alta | Pendiente |
| **CFL-005** | Modelo de custodia de wallets | ¿Usuarios manejan llaves o custodia centralizada? | A) Custodia centralizada (más simple)<br>B) No-custodial (más descentralizado)<br>C) Híbrido | Alta | Media | Pendiente |
| **CFL-006** | Integración con exchanges | ¿Qué exchange para conversión cripto-fiat? | A) Bitso (mexicano)<br>B) Binance (más opciones)<br>C) Múltiples | Media | Baja | Pendiente |
| **CFL-007** | Lenguaje de contratos | ¿Solidity o alternativa? | A) Solidity (estándar)<br>B) Vyper (más seguro) | Media | Media | Pendiente |

---

## 8. Glosario de Términos

### Términos Técnicos

**Blockchain:** Tecnología de registro distribuido que almacena información de forma inmutable y transparente en bloques enlazados criptográficamente.

**Smart Contract:** Programa autoejecutado que corre en blockchain y ejecuta lógica de negocio de forma autónoma cuando se cumplen condiciones predefinidas.

**Token ERC-20:** Estándar de token fungible en la red Ethereum (y compatibles como Polygon), donde cada unidad es intercambiable por otra.

**Wallet:** Cuenta digital que almacena tokens y permite realizar transacciones en blockchain. Identificada por una dirección única (0x...).

**Hash:** Identificador único generado mediante algoritmo criptográfico a partir de datos. Cualquier cambio en los datos genera un hash diferente.

**Gas Fee:** Costo de ejecutar una transacción en blockchain, pagado en la criptomoneda nativa de la red (MATIC en Polygon).

**Polygon:** Red blockchain de capa 2 compatible con Ethereum, con transacciones más rápidas y baratas.

**IPFS:** Sistema de almacenamiento descentralizado donde archivos se identifican por su contenido (hash).

**JWT (JSON Web Token):** Estándar para autenticación que permite transmitir información de forma segura entre partes.

**OCR:** Tecnología que extrae texto de imágenes mediante inteligencia artificial.

**API:** Conjunto de funciones que permite que diferentes sistemas se comuniquen entre sí.

### Términos del Dominio

**Clasificación en origen:** Separación de residuos en el lugar donde se generan (hogar) antes de la recolección.

**Reciclable:** Material que puede ser procesado para crear nuevos productos (PET, papel, vidrio, aluminio).

**Orgánico:** Residuo de origen biológico que se descompone naturalmente (restos de comida, hojas).

**Inorgánico:** Residuo que no es de origen biológico. Puede ser reciclable o no reciclable.

**Peligroso:** Residuo que por sus características requiere manejo especial (pilas, medicamentos, electrónicos).

**Relleno sanitario:** Lugar diseñado técnicamente para la disposición final controlada de RSU.

**Pepenador:** Persona que recupera materiales reciclables de la basura, usualmente de forma informal.

**Composta:** Abono orgánico producido mediante descomposición controlada de residuos orgánicos.

**Economía circular:** Modelo económico que busca mantener materiales en uso el mayor tiempo posible.

---

## Apéndices

### A. Tabla de Puntos por Material

| Material | Peso | Puntos Otorgados | Valor Comercial |
|----------|------|------------------|-----------------|
| PET (botellas) | 1 kg | 2 puntos | $4.50-5.00/kg |
| Cartón | 1 kg | 1 punto | ~$2/kg |
| Vidrio | 1 kg | 0.5 puntos | $0.10/kg |
| Aluminio (latas) | 1 kg | 5 puntos | $22/kg |
| Clasificación correcta | - | 10 puntos | Incentivo base |
| Racha 4 semanas | - | 20 puntos | Bonus consistencia |
| Mes perfecto | - | 50 puntos | Premio excepcional |

### B. Arquitectura del Sistema
```mermaid
graph TB
    subgraph "Capa de Presentación"
        AppCiudadano[App Móvil Ciudadano<br/>React Native]
        AppRecolector[App Móvil Recolector<br/>React Native]
        DashboardWeb[Dashboard Web Admin<br/>Next.js]
    end
    
    subgraph "Capa de Aplicación"
        BackendAPI[Backend API<br/>Node.js + Express]
        AuthService[Auth Service]
        UsersService[Users Service]
        PointsService[Points Service]
        ReportsService[Reports Service]
    end
    
    subgraph "Capa de Datos"
        PostgreSQL[(PostgreSQL)]
        IPFS[IPFS Storage]
    end
    
    subgraph "Capa Blockchain"
        Polygon[Polygon PoS]
        RecitToken[RecitCoinToken]
        Registry[RecyclingRegistry]
        Marketplace[RewardMarketplace]
    end
    
    AppCiudadano --> BackendAPI
    AppRecolector --> BackendAPI
    DashboardWeb --> BackendAPI
    BackendAPI --> PostgreSQL
    BackendAPI --> IPFS
    BackendAPI --> Polygon
    Polygon --> RecitToken
    Polygon --> Registry
    Polygon --> Marketplace
```

---

**FIN DEL DOCUMENTO DE REQUISITOS DEL SISTEMA**

**Versión:** 1.0  
**Fecha:** 07 de Febrero de 2025  
**Autor:** Lizeth Nallely López García