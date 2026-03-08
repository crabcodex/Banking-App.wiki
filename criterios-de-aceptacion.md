# Engineering Workflow --- Sistema Bancario

## 1. Estrategia de ramas

Se utiliza **Trunk Based Development con Feature Branches**.

### Ramas principales

-   **main** → Producción
-   **develop** → Integración

### Flujo

main\
↑\
develop\
↑\
feature/\*

### main

Reglas: - Solo merges desde `develop` - Siempre estable - Cada release
se etiqueta

Ejemplo:

v1.0.0\
v1.1.0

### develop

-   Rama de integración
-   Todos los features se integran aquí antes de producción

### feature branches

Ejemplos:

feature/AUTH-01-register\
feature/ACC-03-deposit\
feature/INFRA-04-command-bus

------------------------------------------------------------------------

# 2. Nomenclatura de ramas

Formato:

type/TICKET-description

## Tipos permitidos

-   feature
-   fix
-   hotfix
-   refactor
-   infra
-   docs
-   test

### Ejemplos

feature/AUTH-01-register-customer\
feature/ACC-02-list-accounts\
feature/TRF-01-transfer-own-accounts

fix/AUTH-02-login-error\
fix/ACC-03-balance-calculation

infra/INFRA-04-command-bus\
infra/INFRA-05-event-bus

refactor/accounts-aggregate

docs/api-documentation

------------------------------------------------------------------------

# 3. Convención de commits

Se utiliza **Conventional Commits**.

Formato:

type(scope): message

### Tipos

-   feat
-   fix
-   refactor
-   docs
-   test
-   chore
-   perf

### Ejemplos

feat(auth): implement customer registration\
fix(accounts): prevent negative balance\
refactor(event-store): simplify append logic\
chore(infra): add docker compose for postgres

------------------------------------------------------------------------

# 4. Pull Request Workflow

Flujo:

feature branch → Pull Request → Code Review → QA → Merge a develop

## Reglas

Un PR debe:

-   Tener descripción
-   Estar ligado a un ticket
-   Pasar tests
-   Pasar lint
-   Ser revisado por al menos 1 dev

### Template sugerido

.github/pull_request_template.md

Contenido:

## Ticket

AUTH-01

## Descripción

Implementa registro de cliente.

## Cambios realizados

-   Customer.register()
-   RegisterCustomerHandler
-   Endpoint /auth/register

## Checklist

-   [ ] Tests pasan
-   [ ] Linter pasa
-   [ ] No rompe API existente
-   [ ] Documentación actualizada

------------------------------------------------------------------------

# 5. Criterios para aceptar cambios

### Calidad

-   Código claro
-   No duplicación
-   Buen naming
-   Manejo de errores

### Arquitectura

-   Respeta CQRS
-   No lógica de negocio en controllers
-   Aggregates mantienen invariantes
-   Eventos correctos

### Seguridad

-   Validación de inputs
-   No logs sensibles
-   Tokens protegidos

### Testing

-   Tests unitarios
-   Tests de integración cuando aplica

------------------------------------------------------------------------

# 6. Razones para rechazar un PR

-   Rompe arquitectura
-   Sin tests
-   Lógica de negocio en controller
-   Cambios muy grandes (\>500 líneas)
-   Sin ticket asociado
-   Código difícil de entender
-   Mezcla múltiples features

------------------------------------------------------------------------

# 7. Definition of Done (DoD)

Un ticket se considera terminado cuando:

-   Código implementado
-   Tests unitarios
-   Tests de integración
-   Code review aprobado
-   QA probado
-   Documentación actualizada
-   Merge en develop

------------------------------------------------------------------------

# 8. Reglas de Code Review

## PR pequeños

Recomendado:

300--400 líneas máximo

## 1 feature = 1 PR

No mezclar múltiples funcionalidades en un solo PR.

## Revisar arquitectura primero

Preguntas clave:

-   ¿Respeta el aggregate?
-   ¿El evento es correcto?
-   ¿El handler es claro?

## Naming del dominio

Ejemplos correctos:

Customer.register()\
FundsDeposited\
Account.freeze()

------------------------------------------------------------------------

# 9. Protección de ramas

### develop

-   Require Pull Request
-   Require 1 approval
-   Require passing tests
-   Require up-to-date branch

### main

-   Require Pull Request
-   Require 2 approvals
-   Require passing tests
-   No direct pushes

------------------------------------------------------------------------

# 10. CI obligatorio

Antes de hacer merge:

npm run lint\
npm run test\
npm run build

------------------------------------------------------------------------

# 11. Versionado

Se utiliza **Semantic Versioning**.

Formato:

MAJOR.MINOR.PATCH

Ejemplos:

1.0.0\
1.1.0\
1.1.1

Reglas:

MAJOR → breaking change\
MINOR → nueva feature\
PATCH → bug fix

------------------------------------------------------------------------

# 12. Estructura recomendada del repositorio

repo/ │ ├── backend ├── frontend │ ├── docs │ ├── architecture │ ├──
workflows │ ├── .github │ ├── pull_request_template.md │ └── README.md

------------------------------------------------------------------------

# Regla de oro del equipo

Antes de aprobar un cambio preguntarse:

¿Este cambio hace el sistema más claro o más complejo?

Si lo hace más complejo, se debe refactorizar.
