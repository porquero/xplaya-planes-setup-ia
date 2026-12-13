# xplaya-planes-setup-ia

Planes para cargar en tu entorno de xPlaya.

Un **plan** es el JSON que usa el módulo **Setup IA** de [xPlaya](https://github.com/porquero/xPlaya): una lista de operaciones cerradas (crear entidades, agregar campos, reglas, pantallas…) que se valida contra el esquema real de tu instancia antes de ejecutarse. Más información en <https://xplaya.net/comunidad.html#plan>.

## Cómo usar un plan

1. Abre un archivo de [`planes/`](planes) y copia su contenido.
2. En xPlaya, entra a **Setup IA**, paso 2 (*Plan*), y pégalo.
3. Revisa los avisos de validación y ajusta lo que haga falta.
4. Acepta y ejecuta. Nada se aplica hasta que lo aceptes.

## Cómo compartir un plan

1. Antes de enviarlo, **quita datos propios o sensibles**: nombres de clientes, correos, valores reales.
2. Crea tu archivo en `planes/` con un nombre en minúsculas y guiones, por ejemplo `control-epp.json`.
3. Agrega su ficha a [`index.json`](index.json):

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
4. Abre un Pull Request. Desde la web de GitHub basta con **Add file → Create new file** dentro de `planes/`.

El plan debe traer `"version": 1` y una lista `operaciones` donde cada una tenga `id` (único), `op`, `motivo` y `args`.

Al enviar un plan aceptas que se publique bajo la licencia MIT de este repositorio.

## Estructura

```
index.json      catálogo que lee https://xplaya.net/comunidad.html#plantillas
planes/         un archivo JSON por plan
```
