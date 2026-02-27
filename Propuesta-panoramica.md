# Sistema Bancario — Visión General

**Versión:** 1.0.0  
**Audiencia:** Todo el equipo (producto, diseño, frontend, backend, QA)

---

## 1. Descripción del Proyecto

Sistema bancario digital que permite a clientes (personas físicas y morales) gestionar cuentas bancarias, realizar depósitos, retiros y transferencias entre cuentas propias y de terceros. El sistema implementa **Event Sourcing estricto** como patrón arquitectónico central, garantizando trazabilidad completa, auditabilidad total y cumplimiento regulatorio.

### 1.1 Objetivos de Negocio

| Objetivo | Descripción |
|----------|-------------|
| **Trazabilidad total** | Cada operación financiera queda registrada como evento inmutable — requisito regulatorio bancario |
| **Auditoría completa** | Capacidad de reconstruir el estado de cualquier cuenta en cualquier punto del tiempo |
| **Consistencia financiera** | Cero pérdida de datos, balances siempre exactos, doble contabilidad |
| **Tiempo real** | Actualizaciones inmediatas de saldos y notificaciones |
| **Escalabilidad** | Arquitectura preparada para millones de transacciones diarias |

---

## 2. Conceptos Bancarios Fundamentales

### 2.1 Cliente (Customer)

Un **cliente** es la persona (física o moral) que tiene relación con el banco. Cada cliente pasa por un proceso de **KYC (Know Your Customer)** antes de poder operar.

**Datos de un cliente:**

```
- Identificación única (UUID)
- Tipo: PERSONA_FISICA | PERSONA_MORAL
- Nombre completo / Razón social
- Documento de identidad (INE, pasaporte, RFC)
- Fecha de nacimiento / Fecha de constitución
- Dirección fiscal
- Teléfono y correo electrónico
- Nivel KYC: BASICO | INTERMEDIO | COMPLETO
- Estado: PENDIENTE | ACTIVO | SUSPENDIDO | BLOQUEADO | CERRADO
- Fecha de alta
- Datos de contacto de emergencia
```

**Niveles KYC y límites:**

| Nivel | Requisitos | Límite mensual de operaciones |
|-------|-----------|-------------------------------|
| **BÁSICO** | INE + comprobante domicilio | $50,000 MXN |
| **INTERMEDIO** | + Comprobante ingresos | $500,000 MXN |
| **COMPLETO** | + Visita presencial + referencias | Sin límite |

### 2.2 Cuenta Bancaria (Account)

Una **cuenta bancaria** es el contenedor de fondos asociado a un cliente. Un cliente puede tener **múltiples cuentas** de distintos tipos.

**Tipos de cuenta:**

| Tipo | Descripción | Características |
|------|-------------|-----------------|
| **AHORRO** | Cuenta de ahorro personal | Genera intereses, retiros limitados |
| **CHEQUES** | Cuenta de cheques | Sin intereses, retiros ilimitados, chequera |
| **NOMINA** | Cuenta de nómina | Sin comisiones, domiciliación de pagos |
| **INVERSION** | Cuenta de inversión | Plazos fijos, rendimientos variables |
| **EMPRESARIAL** | Cuenta empresa | Multi-firmante, dispersión de nómina |

**Datos de una cuenta:**

```
- ID único (UUID)
- Número de cuenta (CLABE interbancaria de 18 dígitos)
- Alias (nombre personalizado por el cliente)
- Tipo de cuenta
- Moneda: MXN | USD
- Saldo actual (calculado desde eventos)
- Saldo disponible (saldo actual - retenciones)
- Estado: PENDIENTE | ACTIVA | CONGELADA | BLOQUEADA | CERRADA
- Fecha de apertura
- Fecha de último movimiento
- Titular (customer_id)
- Co-titulares (opcional, lista de customer_ids)
- Límites diarios de operación
- Versión del agregado (para Event Sourcing)
```

**Estados de una cuenta y transiciones:**

```
PENDIENTE => ACTIVA => CONGELADA => ACTIVA
                                        │
             ACTIVA => BLOQUEADA => ACTIVA (requiere aprobación)
                
             ACTIVA => CERRADA (terminal, irreversible)
```

### 2.3 Transacción (Transaction)

Una **transacción** es cualquier operación que modifica el saldo de una o más cuentas. En Event Sourcing, cada transacción genera uno o más eventos inmutables.

**Tipos de transacción:**

| Tipo | Descripción | Cuentas afectadas |
|------|-------------|-------------------|
| **DEPOSITO** | Ingreso de fondos | 1 cuenta (crédito) |
| **RETIRO** | Extracción de fondos | 1 cuenta (débito) |
| **TRANSFERENCIA_PROPIA** | Entre cuentas del mismo cliente | 2 cuentas (débito + crédito) |
| **TRANSFERENCIA_TERCEROS** | A cuenta de otro cliente | 2 cuentas (débito + crédito) |
| **TRANSFERENCIA_INTERBANCARIA** | A cuenta en otro banco (SPEI) | 1 cuenta local (débito) + sistema externo |
| **PAGO_SERVICIO** | Pago de servicios | 1 cuenta (débito) |
| **DOMICILIACION** | Cargo automático recurrente | 1 cuenta (débito) |
| **DEVOLUCION** | Reversa de operación | 1 o 2 cuentas |

**Datos de una transacción:**

```
- ID único (UUID)
- ID de correlación (para agrupar eventos relacionados)
- Tipo de transacción
- Cuenta origen (para débitos)
- Cuenta destino (para créditos)
- Monto
- Moneda
- Concepto / Descripción
- Referencia numérica
- Estado: PENDIENTE | EN_PROCESO | COMPLETADA | RECHAZADA | REVERTIDA
- Fecha de solicitud
- Fecha de ejecución
- Canal: BANCA_LINEA | APP_MOVIL | VENTANILLA | ATM | API
- IP / Dispositivo (para auditoría)
```

---

## 3. Funcionalidades del Sistema

### 3.1 Módulo de Identidad y Autenticación (IAM)

**Funcionalidades:**

| # | Funcionalidad | Descripción |
|---|--------------|-------------|
| 1 | **Registro de cliente** | Alta de nuevo cliente con documentación KYC |
| 2 | **Verificación de identidad** | Validación de documentos, verificación biométrica |
| 3 | **Login con credenciales** | Email/teléfono + contraseña (bcrypt, Argon2) |
| 4 | **Autenticación multi-factor (MFA)** | TOTP (Google Authenticator), SMS OTP, Email OTP |
| 5 | **Tokens de sesión** | JWT con refresh tokens, rotación automática |
| 6 | **Autorización basada en roles** | RBAC: CLIENTE, CAJERO, EJECUTIVO, AUDITOR, ADMIN |
| 7 | **Device fingerprinting** | Registro de dispositivos confiables |
| 8 | **Bloqueo por intentos fallidos** | 5 intentos → bloqueo 15 min, 10 → bloqueo 24h |
| 9 | **Recuperación de contraseña** | OTP por email/SMS + nueva contraseña |
| 10 | **Cierre de sesión remoto** | Invalidar todas las sesiones activas |

**Roles y permisos:**

| Rol | Permisos |
|-----|----------|
| **CLIENTE** | Ver sus cuentas, operar con sus cuentas, ver historial propio |
| **CAJERO** | Realizar depósitos/retiros en ventanilla, consultar cuentas |
| **EJECUTIVO** | Crear cuentas, aprobar operaciones, gestionar clientes |
| **AUDITOR** | Lectura total, reportes, consulta de eventos (sin operaciones) |
| **ADMIN** | Todo lo anterior + configuración del sistema, gestión de usuarios internos |

### 3.2 Módulo de Gestión de Cuentas

**Funcionalidades:**

| # | Funcionalidad | Descripción |
|---|--------------|-------------|
| 1 | **Apertura de cuenta** | Crear nueva cuenta asociada a un cliente |
| 2 | **Consulta de cuenta** | Ver detalle, saldo, estado |
| 3 | **Listado de cuentas** | Ver todas las cuentas del cliente |
| 4 | **Modificar alias** | Cambiar nombre personalizado |
| 5 | **Congelar cuenta** | Suspensión temporal (por cliente o banco) |
| 6 | **Descongelar cuenta** | Reactivación |
| 7 | **Bloquear cuenta** | Por fraude, orden judicial, etc. |
| 8 | **Cerrar cuenta** | Cierre definitivo (saldo debe ser 0) |
| 9 | **Agregar co-titular** | Añadir otro cliente como titular |
| 10 | **Configurar límites** | Límites diarios de retiro/transferencia |

### 3.3 Módulo de Operaciones Financieras

**Funcionalidades:**

| # | Funcionalidad | Descripción |
|---|--------------|-------------|
| 1 | **Depósito** | Ingreso de fondos a una cuenta |
| 2 | **Retiro** | Extracción de fondos de una cuenta |
| 3 | **Transferencia entre cuentas propias** | Mover fondos entre cuentas del mismo cliente |
| 4 | **Transferencia a terceros** | Enviar fondos a cuenta de otro cliente |
| 5 | **Transferencia interbancaria (SPEI)** | Enviar fondos a otro banco |
| 6 | **Consulta de saldo** | Saldo actual y disponible |
| 7 | **Estado de cuenta** | Historial de movimientos con filtros |
| 8 | **Comprobante de operación** | PDF descargable con detalles |
| 9 | **Programar transferencia** | Operación diferida (fecha futura) |
| 10 | **Transferencia recurrente** | Programación periódica |

### 3.4 Módulo de Notificaciones

| # | Funcionalidad | Descripción |
|---|--------------|-------------|
| 1 | **Notificación de movimiento** | Push/email/SMS al recibir o enviar fondos |
| 2 | **Alerta de seguridad** | Login desde nuevo dispositivo, cambio de contraseña |
| 3 | **Recordatorio de pago** | Pagos programados próximos a ejecutarse |
| 4 | **Alerta de saldo bajo** | Cuando el saldo cae por debajo de un umbral |

### 3.5 Módulo de Auditoría y Compliance

| # | Funcionalidad | Descripción |
|---|--------------|-------------|
| 1 | **Log de auditoría** | Registro inmutable de toda acción (Event Store) |
| 2 | **Reconstrucción de estado** | Replay de eventos para obtener estado en cualquier punto |
| 3 | **Reportes regulatorios** | Operaciones mayores a umbrales, operaciones sospechosas |
| 4 | **Anti-fraud scoring** | Detección de patrones anómalos |
| 5 | **Reporte PLD/AML** | Prevención de lavado de dinero |

---

## 4. Reglas de Negocio Globales

### 4.1 Validaciones de Operaciones

```
1. No se puede operar en cuentas CONGELADAS, BLOQUEADAS o CERRADAS
2. El saldo disponible nunca puede ser negativo (sin sobregiro)
3. El monto mínimo de operación es $1.00
4. El monto máximo por transferencia a terceros es $500,000 MXN (nivel KYC COMPLETO)
5. Máximo 100 operaciones por día por cuenta
6. Las transferencias SPEI tienen horario: L-V 6:00-17:30 (horario bancario)
7. Operaciones mayores a $15,000 USD requieren reporte a autoridades (PLD)
8. Una transferencia a terceros requiere MFA (segundo factor)
9. No se puede cerrar una cuenta con saldo > 0
10. Las devoluciones solo aplican dentro de 90 días naturales
```

### 4.2 Reglas de Concurrencia

```
1. Dos operaciones sobre la misma cuenta se procesan secuencialmente (Event Sourcing garantiza esto)
2. Una transferencia es atómica: el débito y crédito suceden en la misma transacción de negocio
3. Si el crédito falla, el débito se revierte automáticamente (compensación)
4. Optimistic Concurrency: cada cuenta tiene una versión; si hay conflicto, se rechaza la operación
```

### 4.3 Reglas de Seguridad

```
1. Contraseñas: mínimo 12 caracteres, mayúsculas, minúsculas, números, símbolos
2. Sesiones expiran en 15 minutos de inactividad
3. Refresh token válido por 7 días máximo
4. MFA obligatorio para: transferencias a terceros, cambio de contraseña, agregar beneficiario
5. Rate limiting: máximo 60 requests por minuto por usuario
6. IP whitelisting para API de administración
7. Todas las comunicaciones sobre TLS 1.3
8. Datos sensibles cifrados en reposo (AES-256)
9. PCI DSS compliance para datos financieros
```

---


