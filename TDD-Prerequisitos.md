# Paso 0: Preparación TDD - Feature "Listar Cuentas"

Antes de escribir la primera línea de código o de prueba (Test-Driven Development), necesitamos definir las reglas del juego. Este documento ilustra el "Paso 0" utilizando la funcionalidad real de **Listar Cuentas** del portal administrativo.

## 1. Requisitos y Criterios de Aceptación
Sin esto, no sabemos qué probar. Aquí definimos *qué* espera el negocio.

**Historia de Usuario:**
> "Como administrador, quiero ver una lista de todas las cuentas bancarias registradas en el sistema para poder consultar su estatus, saldo y tipo, y poder filtrarlas."

**Criterios de Aceptación:**
- [ ] La vista por defecto debe listar las cuentas paginadas (ej. 20 por página).
- [ ] La tabla debe mostrar: Alias (con subtexto de tipo en móvil), Tipo, CLABE, Moneda, Saldo formateado, Estatus (como Badge) y Fecha de Apertura.
- [ ] Se debe poder filtrar por: CLABE (coincidencia parcial), Tipo de cuenta, Moneda y Estatus.
- [ ] Si una cuenta está en estado "PENDING_ACTIVATION" o "SUSPENDED" debe ser claramente identificable.
- [ ] Si no existen cuentas para un filtro, se debe mostrar un "Empty State" claro ("No se encontraron cuentas...").
- [ ] Se debe mostrar un estado de "Cargando" mientras se obtienen los datos.

## 2. Definición de Casos de Prueba
Transformamos los criterios de aceptación en escenarios (nuestros futuros `it` o `test`).

**Casos Backend (API / Handler):**
1. `it('retorna una lista paginada de cuentas con formato correcto')`
2. `it('aplica los filtros de búsqueda correctamente (ej. por type="AHORRO")')`
3. `it('retorna un array vacío si no hay coincidencias con los filtros')`

**Casos Frontend (Componentes / Hook):**
1. `it('renderiza el estado de carga inicialmente')`
2. `it('renderiza la tabla con los datos mapeados cuando la data es recibida')`
3. `it('renderiza el estado vacío cuando no hay items')`
4. `it('llama a la API con los filtros seleccionados')`

## 3. Diseño Conceptual de la API Pública
Diseñamos el contrato (interfaz) antes de implementarlo, para que tanto el front como el back sepan qué probar.

**Request (Búsqueda):**
```typescript
interface SearchAccountsRequest {
  limit: number;
  offset: number;
  filters?: { field: string; operator: string; value: string }[];
}
```

**Response:**
```typescript
interface AccountListItem {
  id: string;
  alias: string;
  type: string;
  currency: string;
  balance: string; // Decimal
  status: 'PENDING_ACTIVATION' | 'ACTIVE' | 'SUSPENDED' | 'CLOSED';
  clabe: string;
  openedAt: string;
}
```

## 4. Entorno de Pruebas Configurado
Asegurarse de tener el stack listo:
- **Backend:** `vitest` (Runner), `supertest` (E2E API), inyección de dependencias (`tsyringe`) configurada en modo prueba.
- **Frontend:** `vitest`, `@testing-library/react` (Ecosistema de DOM), `Delay / msw` (Mocking de API si se requiere).

---
> **Siguiente paso:** Proceder a ejecutar TDD en el Backend (ver `02-guia-tdd-backend.md`) y luego TDD en el Frontend (ver `03-guia-tdd-frontend.md`).