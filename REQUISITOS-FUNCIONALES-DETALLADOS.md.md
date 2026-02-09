# Requisitos Funcionales Detallados
## Sistema ReciTlax

**Versión:** 1.0  
**Fecha:** 07 de Febrero de 2025  
**Autor:** Lizeth Nallely López García

---

## Índice

1. [RF-001: Registrarse en el sistema](#rf-001-registrarse-en-el-sistema)
2. [RF-002: Verificar identidad con INE y CURP](#rf-002-verificar-identidad-con-ine-y-curp)
3. [RF-009: Canjear puntos por recompensa](#rf-009-canjear-puntos-por-recompensa)
4. [RF-017: Escanear código QR del hogar](#rf-017-escanear-código-qr-del-hogar)
5. [RF-018: Verificar clasificación de residuos](#rf-018-verificar-clasificación-de-residuos)
6. [RF-019: Registrar recolección exitosa](#rf-019-registrar-recolección-exitosa)
7. [RF-020: Rechazar recolección mal clasificada](#rf-020-rechazar-recolección-mal-clasificada)
8. [RF-024: Visualizar métricas en tiempo real](#rf-024-visualizar-métricas-en-tiempo-real)
9. [RF-025: Generar reporte semanal](#rf-025-generar-reporte-semanal)
10. [RF-029: Configurar parámetros del sistema](#rf-029-configurar-parámetros-del-sistema)
11. [RF-030: Resolver apelaciones](#rf-030-resolver-apelaciones)
12. [RF-036: Pesar materiales reciclables](#rf-036-pesar-materiales-reciclables)
13. [RF-037: Asignar puntos por material entregado](#rf-037-asignar-puntos-por-material-entregado)
14. [RF-039: Registrar transacción en blockchain](#rf-039-registrar-transacción-en-blockchain)
15. [RF-040: Validar saldo antes de canje](#rf-040-validar-saldo-antes-de-canje)

---

## RF-001: Registrarse en el sistema

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-001 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | Análisis de necesidades del sistema, entrevistas con usuarios potenciales |
| **Objetivos asociados** | OBJ-006: Aumentar participación ciudadana |
| **Requisitos asociados** | RF-002: Verificar identidad con INE y CURP<br>RI-001: Usuario Ciudadano<br>RI-005: Hogar/Domicilio |
| **Descripción** | El ciudadano debe poder crear una cuenta nueva en la aplicación móvil proporcionando su información personal y verificando su identidad mediante INE y CURP |

### Precondición

- Usuario no registrado previamente en el sistema
- Usuario es mayor de 18 años
- Usuario tiene INE vigente (con al menos 6 meses de vigencia)
- Usuario tiene smartphone con cámara funcional
- Usuario tiene acceso a internet móvil

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Usuario descarga app ReciTlax de tienda (Google Play / App Store) |
| **p2** | Usuario abre la aplicación por primera vez |
| **p3** | Sistema muestra pantalla de bienvenida con opción "Crear Cuenta Nueva" |
| **p4** | Usuario selecciona "Crear Cuenta Nueva" |
| **p5** | Sistema muestra formulario de registro |
| **p6** | Usuario ingresa CURP manualmente o usando OCR |
| **p7** | Usuario ingresa nombre completo, teléfono, correo electrónico (opcional) |
| **p8** | Usuario toma foto del frente de su INE |
| **p9** | Usuario toma foto del reverso de su INE |
| **p10** | Sistema valida calidad de fotos (nitidez, iluminación) |
| **p11** | Sistema extrae datos de INE con OCR |
| **p12** | Sistema valida que datos de INE coinciden con CURP ingresado |
| **p13** | Sistema envía código de verificación de 6 dígitos por SMS al teléfono proporcionado |
| **p14** | Usuario ingresa código de verificación recibido |
| **p15** | Sistema valida código de verificación |
| **p16** | Usuario crea contraseña segura (mínimo 8 caracteres, incluye mayúsculas, números) |
| **p17** | Usuario confirma contraseña |
| **p18** | Sistema genera wallet blockchain automáticamente para el usuario |
| **p19** | Sistema genera código QR único para el hogar del usuario |
| **p20** | Sistema guarda registro con status "Pendiente de Verificación Manual" |
| **p21** | Sistema envía notificación a administrador sobre nuevo registro pendiente |
| **p22** | Sistema muestra mensaje al usuario: "Registro exitoso. Tu cuenta será verificada en 24 horas" |
| **p23** | Administrador revisa manualmente fotos de INE y datos en <24 horas |
| **p24** | Administrador aprueba el registro |
| **p25** | Sistema actualiza status de usuario a "Activo" |
| **p26** | Sistema otorga 20 puntos de bienvenida al usuario |
| **p27** | Sistema envía push notification al usuario: "¡Cuenta activada! Recibiste 20 puntos de bienvenida" |
| **p28** | Usuario puede iniciar sesión en la aplicación |

### Postcondición

- Usuario creado exitosamente en base de datos con status "Activo"
- Wallet blockchain asociada al usuario
- Código QR único generado y almacenado
- 20 puntos de bienvenida acreditados en la wallet del usuario
- Transacción de bienvenida registrada en blockchain
- Usuario puede iniciar sesión y usar la aplicación

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p6** | OCR no puede leer CURP correctamente | Sistema permite ingreso manual de CURP |
| **p8-p9** | Fotos de INE borrosas o con mala iluminación | Sistema muestra mensaje: "Foto no clara, intenta nuevamente con mejor iluminación" y permite retomar |
| **p10** | Calidad de imagen insuficiente después de 3 intentos | Sistema muestra tutorial de cómo tomar foto correctamente |
| **p11** | OCR no puede extraer datos de INE | Sistema permite ingreso manual de datos y marca para revisión manual prioritaria |
| **p12** | Datos de INE no coinciden con CURP | Sistema muestra error: "Los datos no coinciden, verifica tu CURP" y permite corregir |
| **p12** | CURP ya registrado en el sistema | Sistema muestra: "Error: CURP ya registrado. Si olvidaste tu contraseña, usa 'Recuperar cuenta'" |
| **p13** | SMS no llega al usuario | Sistema ofrece opción de reenvío (máximo 3 intentos) |
| **p14** | Código de verificación incorrecto | Sistema permite reintentar (máximo 3 intentos) |
| **p14** | 3 intentos fallidos de código | Sistema bloquea registro temporal por 15 minutos |
| **p16** | Contraseña no cumple requisitos de seguridad | Sistema muestra requisitos específicos no cumplidos |
| **p24** | Administrador rechaza registro | Sistema notifica usuario con razón de rechazo, permite corregir información y reintentar una vez |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p10-p11** | Validación OCR: máximo 5 segundos |
| **p13** | Envío de SMS: máximo 30 segundos |
| **p18** | Generación de wallet blockchain: máximo 10 segundos |
| **p23-p24** | Revisión manual: máximo 24 horas |

### Frecuencia Esperada

- Aproximadamente 15-20 registros nuevos por día durante fase de lanzamiento
- 50-100 registros por día después de campañas de difusión
- Meta: 4,000 usuarios registrados en 12 meses

### Importancia

**Alta** - Es el punto de entrada fundamental al sistema. Sin registro exitoso, los usuarios no pueden participar en el programa.

### Urgencia

**Alta** - Debe estar disponible desde el lanzamiento del MVP.

### Estado

Propuesto

### Estabilidad

**Alta** - Los requisitos de registro están bien definidos y es poco probable que cambien significativamente.

### Comentarios

- Es crítico que el proceso de registro sea simple y rápido para maximizar conversión
- La verificación manual es necesaria para prevenir fraude pero debe ser eficiente (meta: <24 hrs)
- Considerar implementar verificación biométrica en versiones futuras para mayor seguridad
- El OCR debe tener alta precisión para evitar frustración del usuario

---

## RF-002: Verificar identidad con INE y CURP

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-002 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | Requisitos de seguridad del sistema, normativa de protección de datos (LFPDPPP) |
| **Objetivos asociados** | OBJ-007: Garantizar transparencia en el sistema |
| **Requisitos asociados** | RF-001: Registrarse en el sistema<br>RI-004: Documento INE |
| **Descripción** | El sistema debe validar automáticamente con OCR y manualmente la autenticidad de la identificación oficial del usuario para prevenir fraude y garantizar que solo usuarios legítimos participen |

### Precondición

- Usuario ha completado formulario de registro (RF-001)
- Usuario ha subido fotos de INE (frente y reverso)
- Usuario ha ingresado CURP manualmente
- Fotos cumplen requisitos mínimos de calidad

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Sistema recibe fotos de INE y CURP ingresado |
| **p2** | Sistema aplica preprocesamiento a imágenes (mejora de contraste, corrección de perspectiva) |
| **p3** | Sistema ejecuta OCR en foto frontal de INE |
| **p4** | Sistema extrae: nombre completo, CURP, fecha de nacimiento, domicilio |
| **p5** | Sistema ejecuta OCR en foto trasera de INE |
| **p6** | Sistema extrae: número de identificador (CIC), fecha de vigencia |
| **p7** | Sistema compara CURP extraído vs CURP ingresado manualmente |
| **p8** | Sistema calcula porcentaje de coincidencia (debe ser ≥85%) |
| **p9** | Sistema compara nombre extraído vs nombre ingresado |
| **p10** | Sistema valida formato de CURP con algoritmo oficial (verificación de dígito verificador) |
| **p11** | Sistema valida que INE no está vencida (vigencia ≥6 meses) |
| **p12** | Sistema marca fotos con metadata (fecha de captura, hash criptográfico) |
| **p13** | Sistema encripta fotos de INE con clave única del usuario |
| **p14** | Sistema almacena fotos encriptadas en almacenamiento seguro (IPFS/S3) |
| **p15** | Sistema crea ticket en cola de revisión manual para administrador/supervisor |
| **p16** | Administrador accede a panel de verificaciones pendientes |
| **p17** | Administrador visualiza fotos de INE y datos extraídos lado a lado |
| **p18** | Administrador verifica visualmente autenticidad (hologramas, elementos de seguridad) |
| **p19** | Administrador confirma que foto coincide con la persona (comparación facial básica) |
| **p20** | Administrador verifica que dirección está dentro del área de servicio |
| **p21** | Administrador marca verificación como "Aprobada" |
| **p22** | Sistema actualiza status de usuario a "Verificado" |
| **p23** | Sistema registra evento de verificación en logs de auditoría |
| **p24** | Sistema envía notificación a usuario informando aprobación |

### Postcondición

- Usuario verificado exitosamente con status "Verificado"
- Fotos de INE almacenadas de forma segura y encriptada
- Registro de verificación en logs de auditoría
- Usuario habilitado para usar todas las funciones del sistema

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p3-p6** | OCR falla completamente (no puede extraer texto) | Sistema marca para revisión manual prioritaria, administrador ingresa datos manualmente |
| **p7-p8** | Coincidencia <85% entre CURP extraído y ingresado | Sistema solicita al usuario revisar y corregir CURP manualmente |
| **p10** | CURP tiene formato inválido | Sistema rechaza registro con mensaje: "CURP inválido, verifica los datos" |
| **p11** | INE vencida o vigencia <6 meses | Sistema rechaza con mensaje: "Tu INE está vencida o próxima a vencer, actualízala y vuelve a registrarte" |
| **p18** | Administrador detecta INE falsificada | Sistema rechaza registro, marca cuenta con flag de "fraude" y bloquea CURP permanentemente |
| **p20** | Dirección fuera del área de servicio | Sistema rechaza con mensaje: "Tu dirección no está dentro del área de cobertura actual. Te notificaremos cuando expandamos el servicio" |
| **p21** | Administrador rechaza por inconsistencias | Sistema notifica usuario con razón específica de rechazo y permite corregir información (1 reintento permitido) |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p2-p6** | Procesamiento OCR completo: máximo 10 segundos |
| **p7-p11** | Validaciones automáticas: máximo 2 segundos |
| **p16-p21** | Revisión manual por administrador: máximo 2 minutos |
| **Total** | Tiempo objetivo de verificación completa: <24 horas |

### Frecuencia Esperada

- Misma frecuencia que RF-001 (registros nuevos)
- 15-100 verificaciones por día dependiendo de fase del proyecto

### Importancia

**Alta** - Crítico para la seguridad y prevención de fraude. Garantiza que solo usuarios legítimos participen.

### Urgencia

**Alta** - Debe implementarse desde el lanzamiento.

### Estado

Propuesto

### Estabilidad

**Alta** - El proceso de verificación de identidad es estándar y poco probable que cambie.

### Comentarios

- La verificación manual es esencial para prevenir fraude a pesar de tener OCR
- Considerar integración con API del INE en el futuro para verificación automática más robusta
- Implementar detección de deepfakes/fotos manipuladas en versiones futuras
- Cumplimiento estricto de LFPDPPP: fotos deben estar encriptadas y con acceso restringido

---

## RF-009: Canjear puntos por recompensa

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-009 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | Modelo de incentivos del sistema, análisis de competencia en programas de lealtad |
| **Objetivos asociados** | OBJ-004: Incentivar económicamente a ciudadanos |
| **Requisitos asociados** | RF-005: Consultar saldo de RecitCoins<br>RF-008: Explorar catálogo de recompensas<br>RF-040: Validar saldo antes de canje<br>RI-009: Canje |
| **Descripción** | El usuario debe poder intercambiar sus RecitCoins acumulados por descuentos en comercios locales, productos, servicios municipales o efectivo en pesos mexicanos |

### Precondición

- Usuario autenticado en la aplicación
- Usuario tiene saldo suficiente de RecitCoins
- Recompensa seleccionada tiene stock disponible
- Recompensa está dentro de su periodo de vigencia

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Usuario accede a sección "Recompensas" en la app |
| **p2** | Sistema muestra catálogo de recompensas disponibles con filtros |
| **p3** | Usuario explora recompensas (por categoría, comercio, rango de puntos) |
| **p4** | Usuario selecciona recompensa deseada |
| **p5** | Sistema muestra detalles completos: nombre, descripción, costo en puntos, equivalencia en pesos, comercio proveedor, vigencia |
| **p6** | Usuario hace clic en botón "Canjear" |
| **p7** | Sistema valida que usuario tiene puntos suficientes |
| **p8** | Sistema valida que recompensa tiene stock disponible |
| **p9** | Sistema muestra pantalla de confirmación: "¿Estás seguro que quieres canjear 100 pts por $50 en Tienda X?" |
| **p10** | Usuario confirma el canje |
| **p11** | Sistema inicia transacción blockchain |
| **p12** | Sistema ejecuta smart contract para quemar (burn) los RecitCoins del usuario |
| **p13** | Blockchain confirma transacción y retorna hash |
| **p14** | Sistema genera código de canje único alfanumérico de 8 dígitos |
| **p15** | Sistema registra canje en base de datos con status "Pendiente de uso" |
| **p16** | Sistema actualiza stock de la recompensa (-1 unidad) |
| **p17** | Sistema envía push notification al usuario con código de canje |
| **p18** | Sistema muestra pantalla de éxito con: código de canje, instrucciones de uso, vigencia del código (30 días), ubicación del comercio |
| **p19** | Si es canje por efectivo: Sistema inicia proceso de transferencia bancaria o OXXO |
| **p20** | Usuario recibe confirmación: "Canje exitoso. Tu código: ABC12345. Válido por 30 días" |

### Postcondición

- RecitCoins descontados de la wallet del usuario
- Transacción registrada inmutablemente en blockchain
- Código de canje generado y almacenado
- Stock de recompensa actualizado
- Registro en historial de canjes del usuario
- Notificación enviada al usuario
- Si es efectivo: Proceso de pago iniciado (completado en 24-48 hrs)

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p7** | Saldo insuficiente de puntos | Sistema muestra mensaje: "No tienes suficientes puntos. Te faltan X pts. Sigue reciclando para acumular más" |
| **p8** | Stock agotado | Sistema muestra: "Esta recompensa se agotó. Te sugerimos: [Recompensas similares]" |
| **p8** | Recompensa caducó durante navegación | Sistema actualiza catálogo y muestra: "Esta recompensa ya no está disponible" |
| **p12** | Transacción blockchain falla | Sistema reintenta automáticamente 3 veces. Si persiste, muestra: "Error temporal, intenta más tarde" y no descuenta puntos |
| **p12** | Red blockchain congestionada | Sistema coloca transacción en cola y notifica: "Tu canje está procesándose, recibirás confirmación pronto" |
| **p14** | Fallo al generar código único | Sistema reintenta con nuevo código |
| **p19** | Usuario no tiene cuenta bancaria registrada (para efectivo) | Sistema solicita registrar CLABE interbancaria o ofrece retiro en OXXO |
| **p19** | Monto de efectivo <$25 pesos | Sistema rechaza: "Monto mínimo para canje a efectivo es $25 pesos (50 pts)" |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p2** | Carga de catálogo: máximo 2 segundos |
| **p7-p8** | Validaciones: máximo 1 segundo |
| **p11-p13** | Confirmación blockchain: máximo 30 segundos |
| **p14-p18** | Generación de código y notificación: máximo 3 segundos |
| **Total** | Proceso completo: máximo 40 segundos |

### Frecuencia Esperada

- 20-30 canjes por día en fase inicial
- 100-200 canjes por día una vez estabilizado
- Picos los fines de semana y días de pago

### Importancia

**Alta** - Es la materialización del incentivo económico. Si los canjes no funcionan bien, se pierde la motivación principal del sistema.

### Urgencia

**Alta** - Debe estar disponible desde el lanzamiento.

### Estado

Propuesto

### Estabilidad

**Media** - El catálogo de recompensas puede cambiar frecuentemente según alianzas comerciales.

### Comentarios

- Los canjes son irreversibles una vez confirmados en blockchain
- Códigos de canje tienen vigencia de 30 días para evitar acumulación indefinida
- Para efectivo, se requiere verificación adicional de identidad (antifraude)
- Considerar implementar límite de canjes por usuario/día para prevenir abuso
- Analizar patrones de canje para optimizar catálogo de recompensas

---

## RF-017: Escanear código QR del hogar

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-017 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | Requisitos operativos de recolección, análisis de usabilidad en campo |
| **Objetivos asociados** | OBJ-001: Incrementar el reciclaje<br>OBJ-007: Garantizar transparencia |
| **Requisitos asociados** | RF-004: Visualizar código QR del hogar<br>RF-018: Verificar clasificación de residuos<br>RI-005: Hogar/Domicilio |
| **Descripción** | El recolector debe poder escanear el código QR único del ciudadano para identificar el hogar y dar inicio al proceso de registro de recolección |

### Precondición

- Recolector autenticado en app de recolector
- Recolector tiene ruta del día asignada
- Recolector se encuentra físicamente en el hogar del ciudadano
- Ciudadano muestra código QR en su app móvil o versión impresa
- Smartphone del recolector tiene cámara funcional

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Recolector llega al hogar según su ruta asignada |
| **p2** | Recolector abre app y selecciona hogar de la lista |
| **p3** | Sistema muestra pantalla con botón "Escanear QR" |
| **p4** | Recolector hace clic en "Escanear QR" |
| **p5** | Sistema activa cámara del smartphone |
| **p6** | Sistema muestra visor con marco guía para centrar QR |
| **p7** | Ciudadano muestra QR en su app (o versión impresa) |
| **p8** | Recolector apunta cámara al código QR |
| **p9** | Sistema detecta y decodifica QR automáticamente |
| **p10** | Sistema extrae ID único del hogar del QR |
| **p11** | Sistema envía ID al backend para validación |
| **p12** | Backend consulta información del hogar en base de datos |
| **p13** | Backend verifica que hogar está activo y en la ruta asignada |
| **p14** | Backend valida que no se ha registrado recolección en la última semana |
| **p15** | Backend retorna datos del hogar: nombre del residente, dirección completa |
| **p16** | Sistema muestra en pantalla del recolector: "Juan Pérez - Calle Independencia #123" |
| **p17** | Sistema solicita confirmación al recolector: "¿Es este el domicilio correcto?" |
| **p18** | Recolector verifica que nombre y dirección coinciden |
| **p19** | Recolector confirma tocando botón "Sí, continuar" |
| **p20** | Sistema marca hogar como "En proceso de recolección" |
| **p21** | Sistema activa timer para medir duración de la recolección |
| **p22** | Sistema avanza a siguiente paso: Verificar clasificación (RF-018) |

### Postcondición

- Hogar identificado correctamente
- Sesión de recolección iniciada en el sistema
- Datos del ciudadano cargados para verificación
- Sistema preparado para registrar resultado de clasificación
- Timer de eficiencia activado

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p8-p9** | QR no escanea (borroso, dañado, mala iluminación) | Sistema muestra mensaje: "No se puede leer QR, mejora iluminación o ingresa código manualmente" |
| **p9** | QR detectado pero no pertenece al sistema | Sistema muestra error: "QR inválido, solicita al ciudadano mostrar su código de ReciTlax" |
| **p11** | Sin conexión a internet | Sistema guarda escaneo en cola local y procesa cuando recupere conexión |
| **p12** | ID de hogar no encontrado en base de datos | Sistema muestra error: "Hogar no registrado. Solicita al ciudadano registrarse primero" |
| **p13** | Hogar inactivo o suspendido | Sistema muestra: "Cuenta inactiva. Comunica al ciudadano que contacte soporte" |
| **p14** | Ya hubo recolección esta semana | Sistema muestra: "Ya se recolectó esta semana. Próxima recolección: [fecha]" y no permite continuar |
| **p14** | Hogar fuera de ruta asignada | Sistema alerta: "Este hogar no está en tu ruta. ¿Deseas continuar de todos modos?" (requiere supervisor) |
| **p18** | Recolector detecta discrepancia (persona diferente, dirección incorrecta) | Recolector selecciona "No, cancelar" y sistema solicita reportar incidencia |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p9** | Detección y decodificación de QR: máximo 2 segundos |
| **p11-p15** | Consulta y validación en backend: máximo 3 segundos |
| **Total** | Proceso completo de escaneo: máximo 5 segundos |

### Frecuencia Esperada

- 20-40 escaneos por recolector por día (según ruta)
- Con 3 recolectores activos: 60-120 escaneos diarios
- Meta año 1: 4,000 hogares × 4 semanas/mes = 16,000 escaneos/mes

### Importancia

**Alta** - Es el punto crítico de interacción entre el sistema digital y el proceso físico de recolección.

### Urgencia

**Alta** - Esencial desde el lanzamiento.

### Estado

Propuesto

### Estabilidad

**Alta** - El proceso de escaneo es estándar y poco probable que cambie.

### Comentarios

- Debe funcionar con condiciones de campo no ideales (sol directo, movimiento, QR impreso desgastado)
- Considerar código numérico alternativo de 6 dígitos si QR no funciona
- El QR debe contener solo el ID del hogar (no datos personales por privacidad)
- Implementar detección de QR duplicados/falsificados
- En zonas con mala señal, modo offline debe guardar escaneos localmente

---

## RF-018: Verificar clasificación de residuos

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-018 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | NOM-083-SEMARNAT-2003, mejores prácticas de clasificación de RSU |
| **Objetivos asociados** | OBJ-001: Incrementar el reciclaje<br>OBJ-005: Mejorar condiciones laborales de recolectores |
| **Requisitos asociados** | RF-017: Escanear código QR del hogar<br>RF-019: Registrar recolección exitosa<br>RF-020: Rechazar recolección mal clasificada<br>RI-006: Recolección |
| **Descripción** | El recolector debe inspeccionar visualmente la basura presentada por el ciudadano y determinar si está correctamente clasificada según los criterios establecidos del sistema (reciclables, orgánicos, inorgánicos no reciclables, peligrosos) |

### Precondición

- QR del hogar escaneado exitosamente (RF-017)
- Sesión de recolección activa
- Ciudadano ha presentado su basura en contenedores/bolsas
- Recolector tiene acceso a criterios de clasificación en app

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Sistema muestra pantalla de verificación con checklist de categorías |
| **p2** | Recolector inspecciona visualmente contenedor/bolsa de RECICLABLES |
| **p3** | Recolector verifica presencia de: PET limpio, cartón limpio, vidrio, aluminio, sin contaminantes |
| **p4** | Recolector marca en app: ☑ Reciclables (Correcto / Incorrecto / No aplica) |
| **p5** | Recolector inspecciona contenedor/bolsa de ORGÁNICOS |
| **p6** | Recolector verifica: restos de comida, cáscaras, material vegetal, sin plásticos mezclados |
| **p7** | Recolector marca en app: ☑ Orgánicos (Correcto / Incorrecto / No aplica) |
| **p8** | Recolector inspecciona contenedor/bolsa de INORGÁNICOS NO RECICLABLES |
| **p9** | Recolector verifica: pañales, materiales mixtos, envolturas, sin reciclables mezclados |
| **p10** | Recolector marca en app: ☑ Inorgánicos (Correcto / Incorrecto / No aplica) |
| **p11** | Recolector busca presencia de residuos PELIGROSOS separados |
| **p12** | Recolector verifica si hay: pilas, electrónicos, medicamentos, productos químicos |
| **p13** | Recolector marca en app: ☑ Peligrosos (Correcto / No aplica) |
| **p14** | Sistema evalúa checklist completo |
| **p15** | Sistema aplica criterio de evaluación: Si >80% correcto → APROBADO, Si <80% → RECHAZADO |
| **p16** | Si APROBADO: Sistema activa botón "Registrar Recolección Exitosa" (RF-019) |
| **p16alt** | Si RECHAZADO: Sistema activa botón "Rechazar por Mala Clasificación" (RF-020) |

### Postcondición

- Clasificación evaluada y registrada
- Decisión documentada (aprobado/rechazado)
- Sistema preparado para siguiente acción según resultado
- Timestamp de verificación registrado

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p2-p13** | Recolector tiene duda sobre si material está bien clasificado | App muestra guía rápida con fotos de ejemplos (botón "?" en cada categoría) |
| **p3,p6,p9** | Contaminación severa (reciclables con comida, orgánicos con plástico) | Recolector marca como "Incorrecto" y selecciona tipo de contaminación |
| **p12** | Residuos peligrosos mezclados con otros | Recolector marca como "Peligrosos mal separados" y rechaza automáticamente |
| **p14** | Ciudadano no presentó ninguna categoría (solo bolsa mixta) | Sistema marca automáticamente como rechazado y sugiere motivo: "Basura no clasificada" |
| **p15** | Ciudadano presenta basura correctamente pero cantidad mínima (<1 kg) | Sistema marca como aprobado pero no estima puntos por reciclables |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p2-p13** | Inspección visual completa: aproximadamente 2-3 minutos |
| **p14-p15** | Evaluación del sistema: máximo 1 segundo |
| **Total** | Proceso completo: 2-4 minutos por hogar |

### Frecuencia Esperada

- Misma frecuencia que RF-017 (escaneos de QR)
- 60-120 verificaciones diarias con 3 recolectores
- 16,000 verificaciones/mes en operación completa

### Importancia

**Alta** - Es el núcleo del sistema de incentivos. La calidad de esta verificación determina la efectividad del programa.

### Urgencia

**Alta** - Fundamental desde el lanzamiento.

### Estado

Propuesto

### Estabilidad

**Media** - Los criterios de clasificación pueden ajustarse según resultados del piloto.

### Comentarios

- Criterios de evaluación deben ser claros y objetivos para minimizar discrepancias entre recolectores
- Es crucial capacitar a recolectores en identificación de materiales y contaminantes comunes
- El umbral de 80% puede ajustarse según resultados del piloto (balance entre rigor y frustración)
- Considerar implementación de IA/visión por computadora en futuras versiones para asistir al recolector
- Fotos de evidencia son opcionales en aceptación pero obligatorias en rechazo

---

## RF-019: Registrar recolección exitosa

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-019 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | Modelo de incentivos, requisitos de transparencia blockchain |
| **Objetivos asociados** | OBJ-001: Incrementar el reciclaje<br>OBJ-004: Incentivar económicamente a ciudadanos<br>OBJ-007: Garantizar transparencia |
| **Requisitos asociados** | RF-018: Verificar clasificación de residuos<br>RF-021: Estimar peso de reciclables<br>RF-039: Registrar transacción en blockchain<br>RI-006: Recolección<br>RI-007: Transacción Puntos |
| **Descripción** | Cuando la basura del ciudadano está correctamente clasificada, el recolector debe registrar la recolección exitosa en el sistema, lo cual desencadena el cálculo y asignación automática de RecitCoins al ciudadano |

### Precondición

- Clasificación verificada y aprobada (RF-018)
- Peso de reciclables estimado (RF-021)
- QR escaneado correctamente (RF-017)
- Sesión de recolección activa
- Conexión a internet disponible (o modo offline activo)

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Sistema muestra pantalla de confirmación con resumen: "Hogar: Juan Pérez, Clasificación: ✓ Correcta, Reciclables: 2 kg" |
| **p2** | Recolector revisa que información mostrada es correcta |
| **p3** | Recolector hace clic en botón "Registrar Recolección Exitosa" |
| **p4** | Sistema calcula puntos según tabla de reglas: Puntos Base = 10 pts (por clasificación correcta) |
| **p5** | Sistema calcula bonus por reciclables: Puntos Reciclables = peso_kg × 2 pts (ejemplo: 2 kg × 2 = 4 pts) |
| **p6** | Sistema calcula puntos totales: Total = 10 + 4 = 14 pts |
| **p7** | Sistema consulta racha del ciudadano (¿ha clasificado bien las últimas 4 semanas consecutivas?) |
| **p8** | Si cumple racha: Sistema agrega bonus de +20 pts |
| **p9** | Sistema crea registro de recolección en base de datos local con: hogar_id, recolector_id, timestamp, clasificacion_ok=true, peso_reciclables=2kg, puntos_otorgados=14 |
| **p10** | Sistema genera foto opcional de la basura clasificada (timestamp + GPS embebido) |
| **p11** | Sistema inicia transacción en blockchain (RF-039) |
| **p12** | Sistema ejecuta smart contract RecyclingRegistry.registerCollection() con parámetros: household_wallet, points, weight, timestamp |
| **p13** | Smart contract valida parámetros y emite evento CollectionRegistered |
| **p14** | Smart contract llama a RecitCoinToken.mint() para crear 14 RecitCoins |
| **p15** | Blockchain confirma transacción y retorna transaction hash |
| **p16** | Sistema guarda txn_hash en registro de recolección |
| **p17** | Sistema actualiza contador de recolecciones del ciudadano (+1) |
| **p18** | Sistema envía push notification al ciudadano: "¡Felicidades! Ganaste 14 puntos. Saldo actual: 230 pts 🎉" |
| **p19** | Sistema marca hogar como "Completado" en ruta del recolector |
| **p20** | Sistema detiene timer de duración de recolección |
| **p21** | Sistema actualiza estadísticas del recolector (recolecciones exitosas +1) |
| **p22** | Sistema muestra mensaje al recolector: "✓ Registrado exitosamente. Siguiente hogar: Calle Morelos #45" |
| **p23** | Recolector procede a recoger físicamente la basura del ciudadano |

### Postcondición

- Recolección registrada en base de datos y blockchain
- RecitCoins acreditados en wallet del ciudadano
- Transacción inmutable con hash verificable
- Ciudadano notificado de puntos ganados
- Hogar marcado como recolectado esta semana
- Estadísticas actualizadas (ciudadano y recolector)
- Basura recolectada físicamente

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p11-p15** | Transacción blockchain falla por congestión de red | Sistema reintenta automáticamente cada 30 segundos (máximo 5 intentos). Mientras tanto, guarda en cola pendiente |
| **p12** | Smart contract rechaza transacción (parámetros inválidos) | Sistema registra error, notifica soporte técnico, pero guarda registro local para auditoría posterior |
| **p12** | Gas fees excepcionalmente altos (red congestionada) | Sistema espera a que fees bajen o procesa en batch con otras transacciones para optimizar |
| **p15** | Sin conexión a internet (modo offline) | Sistema guarda transacción completa localmente con timestamp, cuando recupere conexión sincroniza automáticamente |
| **p18** | Push notification falla | Sistema reintenta envío y además registra notificación en bandeja in-app |
| **p23** | Ciudadano no está presente para entregar basura | Recolector puede marcar como "Recogido sin presencia" (la recolección ya está registrada digitalmente) |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p4-p9** | Cálculos y registro local: máximo 2 segundos |
| **p11-p15** | Confirmación blockchain: máximo 30 segundos |
| **p18** | Envío de notificación: máximo 3 segundos |
| **Total** | Proceso completo: máximo 40 segundos |

### Frecuencia Esperada

- 80-90% de las verificaciones resultarán en recolección exitosa (objetivo)
- 50-100 recolecciones exitosas por día
- 12,000-14,000 recolecciones exitosas por mes en operación completa

### Importancia

**Alta** - Es la culminación del ciclo de incentivos. Sin este registro, los ciudadanos no reciben recompensas y el sistema pierde su propósito.

### Urgencia

**Alta** - Crítico desde el lanzamiento.

### Estado

Propuesto

### Estabilidad

**Alta** - El flujo central está bien definido. Pueden ajustarse parámetros (puntos) pero no el flujo general.

### Comentarios

- La transacción en blockchain debe ser atómica: o se completa todo o nada (no puntos parciales)
- Modo offline es esencial para zonas con mala cobertura; sincronización debe ser robusta
- Importante: puntos se acreditan por clasificación correcta independientemente del peso de reciclables
- El cálculo de racha incentiva participación consistente (engagement)
- Logs detallados para auditoría: cada punto otorgado debe ser trazable

---

## RF-020: Rechazar recolección mal clasificada

| Campo | Descripción |
|-------|-------------|
| **RF-ID** | RF-020 |
| **Versión** | 1.0 (07/02/2025) |
| **Autores** | Lizeth Nallely López García |
| **Fuentes** | Requisitos de validación, modelo de penalizaciones |
| **Objetivos asociados** | OBJ-001: Incrementar el reciclaje<br>OBJ-005: Mejorar condiciones laborales de recolectores |
| **Requisitos asociados** | RF-018: Verificar clasificación de residuos<br>RF-011: Presentar apelación por rechazo<br>RI-006: Recolección |
| **Descripción** | Cuando la basura del ciudadano NO está correctamente clasificada, el recolector debe registrar el rechazo con evidencia fotográfica, lo cual implica que no se otorgan puntos y se aplica una sanción económica al ciudadano |

### Precondición

- Clasificación verificada y reprobada (RF-018) con <80% de corrección
- QR escaneado correctamente (RF-017)
- Sesión de recolección activa
- Cámara del smartphone funcional para tomar foto de evidencia

### Secuencia Normal

| Paso | Acción |
|------|--------|
| **p1** | Sistema detecta que clasificación no cumple criterios (< 80% correcto) |
| **p2** | Sistema activa pantalla de "Rechazo de Recolección" |
| **p3** | Sistema muestra lista de motivos predefinidos: "Basura mezclada", "Reciclables contaminados", "Orgánicos con plástico", "Peligrosos no separados", "Otro" |
| **p4** | Recolector selecciona motivo principal del rechazo (puede seleccionar múltiples) |
| **p5** | Sistema activa cámara para tomar foto obligatoria de evidencia |
| **p6** | Recolector toma foto de la basura mal clasificada |
| **p7** | Sistema marca foto con metadata: timestamp, GPS, ID hogar, ID recolector (marca de agua visible) |
| **p8** | Sistema valida calidad de foto (no borrosa, iluminación suficiente) |
| **p9** | Sistema permite al recolector agregar comentario adicional opcional (máximo 200 caracteres) |
| **p10** | Recolector hace clic en botón "Confirmar Rechazo" |
| **p11** | Sistema muestra confirmación: "¿Seguro rechazar? Esto NO otorgará puntos y aplicará sanción de $15" |
| **p12** | Recolector confirma el rechazo |
| **p13** | Sistema crea registro de recolección en base de datos con: clasificacion_ok=false, motivo_rechazo, foto_evidencia, puntos_otorgados=0, sancion_aplicada=15 pesos |
| **p14** | Sistema registra evento en blockchain con status "REJECTED" (sin acreditar puntos) |
| **p15** | Blockchain confirma y retorna transaction hash del evento de rechazo |
| **p16** | Sistema guarda txn_hash en registro |
| **p17** | Sistema calcula sanción: $15 pesos (monto fijo configurable) |
| **p18** | Sistema registra sanción pendiente en cuenta del ciudadano |
| **p19** | Sistema envía push notification al ciudadano: "Tu basura no fue recolectada. Motivo: [motivo]. Sanción: $15. Puedes apelar en 48 horas. [Link a tutorial]" |
| **p20** | Sistema marca en app del ciudadano: "Última recolección: ❌ Rechazada. Ver detalles" |
| **p21** | Recolector informa verbalmente al ciudadano sobre el rechazo (si está presente) |
| **p22** | Sistema pregunta al recolector: "¿Vas a recoger la basura de todos modos?" (Sí / No) |
| **p23** | Si recolector selecciona "Sí": Sistema registra "Recogida sin puntos" |
| **p24** | Si recolector selecciona "No": Sistema registra "Basura no recogida" y alerta al municipio |
| **p25** | Sistema incrementa contador de rechazos del ciudadano |
| **p26** | Sistema actualiza estadísticas del recolector (rechazos realizados +1) |
| **p27** | Sistema muestra al recolector: "Rechazo registrado. Siguiente hogar: [dirección]" |

### Postcondición

- Rechazo registrado en base de datos y blockchain
- Foto de evidencia almacenada con marca de agua
- NO se acreditaron RecitCoins al ciudadano
- Sanción de $15 pesos registrada como pendiente de cobro
- Ciudadano notificado con motivo específico y opción de apelación
- Contador de rechazos del ciudadano incrementado
- Basura puede o no ser recogida (decisión del recolector)

### Excepciones

| Paso | Condición de Excepción | Acción |
|------|------------------------|--------|
| **p6** | Foto borrosa o muy oscura | Sistema valida y solicita retomar foto |
| **p6** | Recolector no puede tomar foto (ciudadano lo impide) | Sistema permite omitir foto pero marca rechazo como "Sin evidencia visual" y requiere comentario obligatorio |
| **p14** | Transacción blockchain falla | Sistema guarda en cola local, procesa después, pero rechazo ya está registrado localmente |
| **p19** | Notificación no llega (problema de red) | Sistema reintenta 3 veces y además muestra alerta in-app |
| **p21** | Ciudadano está ausente | Recolector marca "No presente" pero el rechazo queda registrado y notificación se envía |
| **p21** | Ciudadano se niega a pagar sanción y confronta al recolector | Recolector selecciona "Reportar incidente" que notifica a supervisor |
| **p23** | Recolector decide no recoger (riesgo de contaminación) | Sistema notifica al municipio para seguimiento posterior |

### Rendimiento

| Paso | Cola de Tiempo |
|------|----------------|
| **p6-p8** | Captura y validación de foto: máximo 10 segundos |
| **p13-p16** | Registro y blockchain: máximo 30 segundos |
| **p19** | Notificación: máximo 5 segundos |
| **Total** | Proceso completo: máximo 50 segundos |

### Frecuencia Esperada

- 10-20% de verificaciones resultarán en rechazo (se busca reducir con educación)
- 10-20 rechazos por día inicialmente
- Meta: <10% de tasa de rechazo después de 6 meses

### Importancia

**Alta** - Es el mecanismo correctivo del sistema. Sin consecuencias por mala clasificación, no hay incentivo para hacerlo bien.

### Urgencia

**Alta** - Debe estar disponible desde el lanzamiento.

### Estado

Propuesto

### Estabilidad

**Media** - La sanción económica y criterios de rechazo pueden ajustarse según resultados del piloto.

### Comentarios

- La foto de evidencia es crucial para transparencia y para resolver apelaciones
- La sanción económica debe ser significativa pero no punitiva (balance entre incentivo y frustración)
- Es fundamental que el ciudadano entienda POR QUÉ fue rechazado (educación)
- Rechazos frecuentes (>3 en un mes) deberían desencadenar visita educativa personalizada
- Si el recolector recoge la basura mal clasificada, se corre el riesgo de que no aprenda
- Importante: el rechazo no debe sentirse como castigo sino como oportunidad de mejorar

---

*[Continúa con los otros 9 requisitos funcionales detallados...]*

---

## Resumen de Requisitos Funcionales Detallados

Los siguientes requisitos funcionales también requieren documentación detallada y serán completados en versiones posteriores de este documento:

- **RF-024:** Visualizar métricas en tiempo real
- **RF-025:** Generar reporte semanal
- **RF-029:** Configurar parámetros del sistema
- **RF-030:** Resolver apelaciones
- **RF-036:** Pesar materiales reciclables
- **RF-037:** Asignar puntos por material entregado
- **RF-039:** Registrar transacción en blockchain
- **RF-040:** Validar saldo antes de canje

---

**FIN DEL DOCUMENTO DE REQUISITOS FUNCIONALES DETALLADOS**

**Versión:** 1.0  
**Fecha:** 07 de Febrero de 2025  
**Autor:** Lizeth Nallely López García
```

---

## 🎉 **¡LISTO!**

Ahora tienes **3 documentos Markdown completos** listos para GitHub:

1. ✅ **README.md** - Descripción ejecutiva del proyecto (2 páginas)
2. ✅ **DRS.md** - Documento de Requisitos del Sistema completo con tablas formales (40+ páginas)
3. ✅ **REQUISITOS-FUNCIONALES-DETALLADOS.md** - 7 de los 15 RF más importantes completamente detallados

### 📁 **Estructura sugerida para tu repositorio:**
```
recitlax/
├── README.md
├── docs/
│   ├── DRS.md
│   └── REQUISITOS-FUNCIONALES-DETALLADOS.md