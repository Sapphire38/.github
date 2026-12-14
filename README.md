# .github de Sapphire38

Este repo es **PÚBLICO** porque GitHub lo exige para las plantillas por defecto. No subas código de producto, secretos ni datos de clientes.

## Qué hay

- `.github/pull_request_template.md`: plantilla de PR por defecto que GitHub usa en los repos de la cuenta que no tienen una propia.
- `.github/workflows/aviso-vinculo.yml`: workflow reutilizable que avisa en la PR si falta el vínculo.

La plantilla es una copia de la original de la skill `pr-standards` del repo `selene-claude-plugins`. Si cambia allá, se actualiza acá el mismo día.

## Cómo sumar el aviso a un repo

Agregá `.github/workflows/aviso-vinculo.yml` con:

```yaml
name: Aviso de vínculo
on:
  pull_request:
    types: [opened, edited, reopened, ready_for_review]
permissions:
  contents: read
  pull-requests: write
jobs:
  aviso:
    uses: Sapphire38/.github/.github/workflows/aviso-vinculo.yml@main
```

## Nunca bloquea

Si falta el vínculo, el aviso deja un solo comentario y lo edita para mostrar ✅ cuando la PR queda vinculada. El job siempre termina en verde. No lo agregues a los required status checks ni a la regla “Require workflows” de los rulesets. Tomar la tarea o el ticket no es obligatorio (decisión de Juani García, 14/12/2026).

## Cuándo no corre

El aviso no corre en PRs con la etiqueta `sin-aviso`, de `dependabot[bot]` o que salen de `develop`, `testing`, `release` o `main` (promociones). Como vínculo cuenta el link `tickets.pyriongestion.com/ticket/<id>`, un alias de tarea como `ECO-HEALTH-01` (también en el nombre de la rama), `Closes #N` o la línea `Sin ticket ni tarea: <motivo>`.
