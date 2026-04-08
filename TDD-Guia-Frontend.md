# Guía TDD Frontend (Avanzado) - Feature "Listar Cuentas"

El TDD Front-End en este proyecto se enfoca primero en la **integración de la vista completa** usando React Testing Library (RTL). En lugar de testear botoncitos aislados sin valor, testeamos flujos de usuario reales (Mockeando o usando providers como QueryClientProvider y MemoryRouter).

Basándonos en ````apps/web/src/portals/admin/features/accounts/__tests__/integration/AccountsListPage.test.tsx ````

## FASE 1: La Primera Prueba y Entorno de Simulación (RED)

Para testear una página con dependencias complejas (TanStack Query, React Router, Toasts), creamos un "wrapper de renderizado":

```	tsx
function renderPage() {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  });

  return render(
    <QueryClientProvider client={queryClient}>
      <ToastProvider>
        <MemoryRouter initialEntries={['/admin/accounts']}>
          <Routes>
            <Route path="/admin/accounts" element={<AccountsListPage />} />
          </Routes>
        </MemoryRouter>
      </ToastProvider>
    </QueryClientProvider>,
  );
}
```

Escribimos la prueba esperando los estados base de la interfaz:
```	tsx
  it('carga las cuentas automáticamente al entrar', async () => {
    renderPage();

    // Estado inicial en la UI
    expect(screen.getByText('Cargando cuentas...')).toBeInTheDocument();

    // Esperamos a que nuestra query (useSearchAccounts) finalice
    await waitFor(() => {
      // "Mi Ahorro" sería un mock real o stub dentro de MSW o del Handler
      expect(screen.getByText('Mi Ahorro')).toBeInTheDocument();
      expect(screen.getByText('Cuenta Cheques')).toBeInTheDocument();
    });
  });
```

> **Resultado TDD:** [RED] **FALLA.**  AccountsListPage ni siquiera tiene la tabla AccountsTable importada o el hook de useSearchAccounts aún no implementa el fetching. No se renderiza la UI deseada.

## FASE 2: Implementando el Hook y los Sub-Componentes (GREEN)

Creamos el componente mínimamente viable invocando a useSearchAccounts() y delegando los estados:

```	tsx
// apps/web/src/portals/admin/features/accounts/pages/AccountsListPage.tsx
export function AccountsListPage() {
  const query = useSearchAccounts({ limit: 20, offset: 0 }); // Hook que consume el endpoint GET /accounts
  
  return (
    <div>
      <AccountFilters onChange={...} /> 
      <AccountsTable items={query.data?.items ?? []} loading={query.isPending} />
    </div>
  );
}
```

> **Resultado TDD:** [GREEN] **PASA.** Al mockear la de red (Ej. usando MSW en tests globales), la cuenta aparece con el Alias "Mi Ahorro" en la pantalla.

## FASE 3: Comportamiento Interactivo - Aplicar Filtros (RED -> GREEN)

El TDD Front-end brilla cuando simulamos interacciones humanas, no solo renders. Simularemos un cambio en un selector (Dropdown) para filtrar por "Tipo de cuenta".

```	tsx
  it('muestra resultados al aplicar un filtro de tipo', async () => {
    const user = userEvent.setup({ delay: null }); // Configuramos la simulación
    renderPage();

    // 1. Encontrar el control de filtro por su etiqueta semántica
    const typeSelect = screen.getByLabelText('Tipo de cuenta');
    
    // 2. Select AHORRO
    await user.selectOptions(typeSelect, 'AHORRO');

    // 3. Esperar a que React Query recargue los datos y la vista se actualice
    await waitFor(() => {
      expect(screen.getByText('Mi Ahorro')).toBeInTheDocument();
      expect(screen.queryByText('Cuenta Cheques')).not.toBeInTheDocument();
    });
  });
```

Para que esta prueba pase (Green):
1. Añadimos estado local a nuestro AccountsListPage para guardar los filtros.
2. Pasamos el updater al AccountFilters (onChange / onApply).
3. Se lo inyectamos al Request del custom Hook useSearchAccounts que automáticamente lanza un **refetch** cuando la dependencia cambia.

## FASE 4: Validando Componentes Unitarios y Casos Especiales

De la misma manera que tenemos tests de integración para la página de listar cuentas, con TDD validamos las sub-vistas, como nuestro "Empty State" y "Clear Filters".

```	tsx
  it('limpia filtros con botón de limpiar', async () => {
    const user = userEvent.setup({ delay: null });
    renderPage();

    // Esperar inicial
    await waitFor(() => expect(screen.getByText('Mi Ahorro')).toBeInTheDocument());

    // Aplicar Filtro que oculta Cheques
    await user.selectOptions(screen.getByLabelText('Tipo de cuenta'), 'AHORRO');
    await waitFor(() => expect(screen.queryByText('Cuenta Cheques')).not.toBeInTheDocument());

    // Limpiar
    const clearButton = screen.getByLabelText('Limpiar filtros');
    await user.click(clearButton);

    // Assert de reseteo a la normalidad
    await waitFor(() => {
      expect(screen.getByText('Mi Ahorro')).toBeInTheDocument();
      expect(screen.getByText('Cuenta Cheques')).toBeInTheDocument();
    });
  });
```

### Resumen del Flujo Frontend con RTL & TanStack Query
Tengo garantía de que si alguien borra un <select> o escribe mal una validación de Tanstack Query, **estas pruebas fallarán**.
Hacer TDD en React es asegurar que "El usuario hace A y ve B", desentendiéndose si estoy usando Tailwind o Styled-Components. El Test nos asegura que la funcionalidad de consultar y filtrar cuentas está acoplada al DOM (Accesibilidad aria-labels) simulando una experiencia humana completa.
