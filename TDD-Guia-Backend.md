# Guía TDD Backend (Avanzado) - Feature "Listar Cuentas"

Esta guía ilustra cómo construimos el ciclo TDD en nuestro backend aplicando arquitectura **CQRS y Event Sourcing**, basándonos exactamente en cómo se implementó la funcionalidad real de **SearchAccounts**.

En CQRS, para leer datos no usamos el Agregado de Dominio (Account), sino un Modelo de Lectura (Read Model) proyectado y su respectivo Query Handler (SearchAccountsHandler).

## FASE 1: La Primera Prueba de Integración (RED)

Antes de tocar la implementación de las clases o de la base de datos, escribimos un test de integración que simula el ciclo de vida completo: emite comandos para abrir cuentas, las proyecta a la tabla de lectura, e intenta consultarlas usando SearchAccountsHandler.

```	typescript
// packages/contexts/accounts/__tests__/integration/SearchAccountsFlow.test.ts
import { describe, it, expect, beforeEach } from 'vitest';
import { SearchAccountsHandler } from '../../src/application/queries/SearchAccountsHandler';
import { SearchAccountsQuery } from '../../src/application/queries/SearchAccountsQuery';

/* Ocultamos parte del setup por brevedad. 
   Asume que inicializamos EventStore, Projections y Repositories aquí. */

describe('SearchAccounts - Flujo de integración', () => {

  it('debe encontrar cuentas por customerId', async () => {
    // 1. Arrange: Abrimos y proyectamos 2 cuentas de prueba
    await openAndProject({ customerId: 'cust-1', alias: 'Cuenta 1' });
    await openAndProject({ customerId: 'cust-2', alias: 'Cuenta 2' });

    const query: SearchAccountsQuery = {
      queryName: 'SearchAccounts',
      criteria: {
        filters: [{ field: 'customerId', operator: 'EQUALS', value: 'cust-1' }],
        limit: 20,
        offset: 0,
      },
    };

    // 2. Act: Llamamos a nuestro handler de lectura
    const result = await searchHandler.execute(query);

    // 3. Assert: Esperamos solo la cuenta correspondiente
    expect(result.items).toHaveLength(1);
    expect(result.items[0].customerId).toBe('cust-1');
    expect(result.total).toBe(1);
  });
});
```

> **Resultado TDD:** [RED] **FALLA.** En este punto SearchAccountsHandler no existe o el objeto result es undefined. No tenemos un Repositorio que maneje la búsqueda.

## FASE 2: El Repositorio de Lectura (GREEN)

Para que el caso base pase, creamos el DrizzleAccountReadRepository y conectamos nuestra consulta.
Implementamos la búsqueda básica de "customerId":

```	typescript
// packages/contexts/accounts/src/infrastructure/persistence/DrizzleAccountReadRepository.ts
import { eq } from 'drizzle-orm';
import { readAccounts } from '../schemas';

export class DrizzleAccountReadRepository {
  constructor(private provider: ReadDrizzleProvider) {}

  async search(criteria: SearchCriteria) {
    const db = this.provider.getDb();
    
    // Implementación inicial sencilla
    const filter = criteria.filters[0];
    const rows = await db.select().from(readAccounts).where(eq(readAccounts.customerId, filter.value));
    
    return { items: rows, total: rows.length, limit: 20, offset: 0 };
  }
}
```

> **Resultado TDD:** [GREEN] **PASA.** Solucionamos el test mínimo. 

## FASE 3: Expandiendo la complejidad y refactorizando (RED -> GREEN)

Una de las ventajas del TDD es que nos permite refactorizar (mejorar la estructura del código) con seguridad, añadiendo nuevos comportamientos. ¿Qué pasa si filtramos por tipo de cuenta usando IN?

**Escribimos otro Test (Red):**
```	typescript
  it('debe filtrar por tipo de cuenta con operador IN', async () => {
    await openAndProject({ customerId: 'cust-1', type: 'AHORRO' });
    await openAndProject({ customerId: 'cust-1', type: 'CHEQUES' });

    const query: SearchAccountsQuery = {
      queryName: 'SearchAccounts',
      criteria: {
        filters: [{ field: 'type', operator: 'IN', value: ['AHORRO'] }],
        limit: 20,
        offset: 0,
      },
    };

    const result = await searchHandler.execute(query);
    expect(result.items[0].type).toBe('AHORRO');
  });
```

Para que esta prueba pase (Green), nuestra lógica del Repositorio ya no puede ser un simple eq(). Refactorizamos construyendo parámetros variables para Drizzle (inArray, eq, like):

```	typescript
// Refactorización en DrizzleAccountReadRepository
const whereFilters = criteria.filters.map(f => {
  if (f.operator === 'IN') return inArray(readAccounts[f.field], f.value);
  if (f.operator === 'EQUALS') return eq(readAccounts[f.field], f.value);
  // ...
});
// inyectar a Drizzle con and(...whereFilters)
```

## FASE 4: Validaciones y Edge Cases (Escenarios Negativos)

El TDD exige probar lo que **no** debe pasar. Sabemos que no se debe poder filtrar arbitrariamente cualquier campo (por cuestiones de performance / evitar data leak).

```	typescript
  it('debe rechazar campo de filtro no permitido (Error Controlado)', async () => {
    const query: SearchAccountsQuery = {
      queryName: 'SearchAccounts',
      criteria: {
        filters: [{ field: 'balance', operator: 'EQUALS', value: '1000' }],
        limit: 20, offset: 0,
      },
    };

    // Validamos que nuestro Handler expulse una excepción explícita (Dominio/Aplicación)
    await expect(searchHandler.execute(query)).rejects.toThrow(/no es filtrable/);
  });
```

Implementación de la validación:
En la capa de aplicación (SearchAccountsHandler), definimos un arreglo estricto o un enum con los campos permitidos y validamos antes de delegarlo a Drizzle, garantizando que el error de validación caiga donde esperamos, antes de saturar o fallar en SQL.

---

Al usar TDD y la inyección real del proyecto, evitamos "saltar" a escribir adaptadores Drizzle sin motivo y avanzamos con total cobertura de tests en cada condición lógica (Limit, Offset, Operador IN, Operador EQUALS).
