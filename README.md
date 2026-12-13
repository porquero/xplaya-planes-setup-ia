# xplaya-planes-setup-ia

Planes listos para cargar en tu instancia de [xPlaya](https://github.com/porquero/xPlaya) con **Setup IA**.

Un **plan** es un archivo JSON con una lista ordenada de operaciones cerradas (crear entidades, agregar campos, relaciones, fórmulas, reglas automáticas, impresión, informes, pantallas…). xPlaya lo valida contra el esquema real de tu instancia antes de ejecutarlo y no aplica nada hasta que tú lo aceptas. Más información en <https://xplaya.net/comunidad.html#plan>.

## Planes disponibles

| Plan | Para quién | Qué muestra | Operaciones |
|---|---|---|---|
| [`carniceria`](planes/carniceria.json) | Negocio pequeño | El plan más simple: productos con categoría, stock y precio en moneda, y su proveedor | 14 |
| [`distribuidora-mayorista`](planes/distribuidora-mayorista.json) | Distribución y venta mayorista | Stock que baja al confirmar un pedido y vuelve al anularlo, descuentos sobre 10% aprobados con botones, comprobante en PDF, tablero por sucursal | 60 |
| [`constructora-obras`](planes/constructora-obras.json) | Construcción | Órdenes de compra con visto bueno de otra persona, gasto contra presupuesto, avance físico, obra cerrada que bloquea sus registros, alerta diaria de entregas atrasadas | 56 |
| [`cooperativa-credito`](planes/cooperativa-credito.json) | Cooperativas y financieras | Solicitud que decide un comité con botones, crédito que nace al aprobar, cuota estimada por fórmula, mora diaria, consentimiento de datos con hora sellada | 60 |
| [`agroexportadora`](planes/agroexportadora.json) | Agroexportación | Trazabilidad por lote, precio en dólares convertido a la moneda base, regla que impide dejar listo un lote con certificación vencida, packing list | 60 |
| [`servicios-tecnicos`](planes/servicios-tecnicos.json) | Mantenimiento y servicio técnico | Contratos con vigencia, plazo de servicio (SLA) con indicador de cumplimiento, repuestos que descuentan stock, conformidad del cliente con botones, informe en PDF | 59 |
| [`tabla-del-sistema`](planes/tabla-del-sistema.json) | Aprender | Un plan con un error a propósito: así ves cómo responde el validador y cómo se corrige | 5 |

El catálogo completo, con etiquetas y estado de cada plan, está en [`index.json`](index.json).

## Cómo usar un plan

1. Abre un archivo de [`planes/`](planes), léelo de arriba abajo (empieza por `resumen`, `supuestos` y `noSoportado`) y copia su contenido.
2. En xPlaya entra a **Setup IA**, paso 2 (*Plan*), y pégalo.
3. Pulsa **Validar** y revisa los avisos. Cada error indica la operación (`id`) y el motivo.
4. Ajusta lo que haga falta: puedes editar, borrar o reordenar operaciones, y el plan se vuelve a validar.
5. Acepta y ejecuta. Si una operación falla, la ejecución se detiene ahí y puedes corregirla y reanudar; las anteriores quedan aplicadas.

### Antes de ejecutar un plan

- **Moneda base.** Los planes con campos de moneda necesitan que `/admin/settings` ya tenga una moneda base, y que la entidad Moneda tenga las tasas de conversión que uses.
- **Registros en Parameter.** Algunos planes buscan a quién pedir una aprobación. Créalos en la entidad Parameter (`code` y `value`, con el id del usuario):

  | Plan | `code` |
  |---|---|
  | `distribuidora-mayorista` | `aprobador_descuentos` |
  | `constructora-obras` | `aprobador_compras` |
  | `cooperativa-credito` | `miembro_comite` |

- **Programador de reglas.** Los planes con reglas programadas (`constructora-obras`, `cooperativa-credito`, `agroexportadora`, `servicios-tecnicos`) requieren que el programador esté activo en el servidor; cada plan indica la hora en que corre.
- **Permisos y tableros.** Un plan no define permisos ni quién ve los tableros: los roles se configuran después a mano. Hasta entonces los tableros los ve solo el administrador.
- **Un plan no se ejecuta dos veces.** Crea entidades con nombres fijos; si ya existen en tu instancia, el validador lo avisa. Pruébalos primero en una instancia de desarrollo.

## Cómo leer un plan

```json
{
  "version": 1,
  "resumen": "Qué resuelve el plan, en una frase.",
  "modulo": { "nombre": "Grupo del menú", "icono": "truck" },
  "operaciones": [
    { "id": "op1", "op": "createEntity", "motivo": "Por qué se hace.", "args": { } }
  ],
  "supuestos": ["Lo que el plan da por hecho y debes preparar tú."],
  "noSoportado": [
    { "requerimiento": "Lo que xPlaya no hace", "alternativa": "Lo más cercano que sí existe." }
  ]
}
```

- `operaciones` se ejecutan en orden; cada una trae `id` único, `op` (de una lista cerrada), `motivo` y `args`.
- `supuestos` y `noSoportado` van siempre presentes: dicen con honestidad qué queda por hacer o qué no se puede configurar.
- `modulo` es opcional: agrupa en el menú las entidades que el plan agrega con `addEntityToModule`.
- Un plan admite hasta 60 operaciones y 10 entidades nuevas.

## Cómo compartir un plan

1. Antes de enviarlo, **quita datos propios o sensibles**: nombres de clientes, correos, valores reales.
2. Valídalo en una instancia de xPlaya (Setup IA → *Validar*) y, si puedes, ejecútalo en una de pruebas.
3. Crea tu archivo en `planes/` con un nombre en minúsculas y guiones, por ejemplo `control-epp.json`.
4. Agrega su ficha a [`index.json`](index.json):

   ```json
   {
     "id": "control-epp",
     "titulo": "Control de EPP",
     "descripcion": "Una o dos frases sobre el caso que cubre.",
     "archivo": "planes/control-epp.json",
     "etiquetas": ["seguridad", "inventario"],
     "estado": "valida",
     "autoria": "Tu nombre o alias"
   }
   ```

   `estado` es `valida` (el plan pasó la validación en una instancia real) o `con-error` (ejemplo didáctico).
5. Abre un Pull Request. Desde la web de GitHub basta con **Add file → Create new file** dentro de `planes/`.

El plan debe traer `"version": 1` y una lista `operaciones` donde cada una tenga `id` (único), `op`, `motivo` y `args`. Incluye siempre `supuestos` y `noSoportado`, aunque vayan vacíos.

Al enviar un plan aceptas que se publique bajo la licencia MIT de este repositorio.

## Estructura

```
index.json      catálogo que lee https://xplaya.net/comunidad.html#plantillas
planes/         un archivo JSON por plan
```
