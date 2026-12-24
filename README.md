# Cotizador AUNA | AUNADOS – Gestión de presupuestos (prototipo)

Prototipo en un solo archivo (`index.html`) del módulo **Gestión de presupuestos** (presupuesto quirúrgico y no quirúrgico). La interfaz está en español y los tickets, pacientes y presupuestos de ejemplo son **ficticios**. Los **conceptos, códigos y tarifas del catálogo son reales**, tomados de los archivos XLSM de Auna.

No necesita servidor, base de datos ni archivos adicionales: los datos van dentro del propio `index.html`.

## Cómo publicarlo en GitHub

1. Sube `index.html` a la raíz del repositorio.
2. Activa GitHub Pages: **Settings → Pages → Branch `main` → carpeta `/ (root)` → Save**.
3. Abre la dirección que GitHub muestra (`https://<usuario>.github.io/<repositorio>/`).

También funciona abriendo `index.html` directamente en el navegador.

## Qué archivos van en el repositorio

| Archivo | ¿Se sube? | Para qué sirve |
|---|---|---|
| `index.html` | **Sí (obligatorio)** | Cotizador completo con los datos incrustados |
| `README.md` | Opcional | Esta guía |
| `build_embed.py` | Opcional | Regenera los datos del HTML cuando cambie la base |
| `cotizador.db` | **No** | Base de origen (≈174 MB); pasa el límite de GitHub |

## Datos reales incluidos

Fuente: `AGC_MACRO_GENERADOR_PPTOS_OCTUBRE_2026.xlsm` (Auna Guardia Civil) y `2026.09.29_DELGADO_MACRO_GENERADOR_PPTOS.xlsm` (Delgado). Los originales no se modificaron ni se ejecutaron sus macros. La trazabilidad (archivo, hoja y sha256) está en el índice incrustado en el HTML (`<script id="indice">`).

| Servicio | Conceptos | Estado |
|---|---|---|
| Servicios clínicos quirúrgicos | 2,778 | Con datos |
| Servicios clínicos procedimientos | 1,321 | Con datos |
| Servicios clínica | 784 | Con datos |
| Exámenes auxiliares | 2,605 | Con datos |
| Materiales especializados | — | Solo rangos y factores de margen (27 rangos) |
| Farmacia hospitalaria, Farmacia SOP, Personal asistencial, Servicios clínicos no quirúrgicos | — | Sin catálogo en la base: ingreso manual |

- **Sedes con tarifas:** Delgado y Auna Guardia Civil. En las demás, el modal avisa que no hay tarifario.
- **Tarifas:** si un concepto tiene más de una tarifa distinta para el mismo financiador y sede, no se elige ninguna y el monto se ingresa a mano. No se inventan tarifas.
- **Unidad de medida y modalidad:** no existen en la base. La tabla `UNIT_CFG` del HTML es una configuración local de reemplazo.
- **Categorías:** la relación categoría → familia de código (PRQ, PRD, FAC, SAN…) es una propuesta por validar con el área.
- **Paquetes:** conceptos con prefijo `PAQ`.

## Carga bajo demanda

Cada servicio está en un bloque comprimido independiente (`<script id="svc0…svc3">`). Al abrir la app no se descomprime ninguno: se descomprime solo cuando el usuario abre ese servicio, y queda en memoria para no repetirse. El HTML pesa ≈4.8 MB (los datos van comprimidos).

## Actualizar los datos

1. Carga los XLSM nuevos en `cotizador.db` (script `cargador_xlsm.py`).
2. Prepara la base y genera los bloques:
   `python3 build_embed.py cotizador.db salida/`
3. Reemplaza en `index.html` el contenido de los bloques `indice` y `svc0…svc3` por los archivos generados (`indice.json` y `svc0.b64…svc3.b64`).

## Reglas de negocio que se mantienen

- Financiador asegurado: tarifa mayor a S/ 0.01 queda bloqueada; igual a 0 o 0.01 es editable.
- Financiador privado: todas las tarifas son editables.
- Materiales especializados: «Precio base» multiplica por el factor del rango que corresponde al importe (equivale al `VLOOKUP(importe; A1:D28; 4; VERDADERO)` de la macro); «Precio con margen» respeta el importe sin factor.

## Pendientes de validación con el área

1. Mapeo de conceptos a categorías y servicios (1,513 conceptos con otros prefijos no están asignados).
2. Unidad de medida y modalidad de tarifación por concepto.
3. Catálogos de Farmacia, Personal asistencial, Materiales y No quirúrgicos.
4. Criterio para elegir entre varias tarifas del mismo concepto y financiador.
5. Revisión de la fórmula de margen de la macro (`N = (K+M)×O`), que parece sumar el porcentaje al importe.

## Rutas (URL por vista)

La demo usa rutas con hash dentro del mismo `index.html`, por lo que funciona en GitHub Pages sin archivos extra y sin 404 al recargar:

| Ruta | Vista |
|---|---|
| `#/gestion-presupuestos` | Bandeja (`/PRES`, `/PAQ`, `/PXS` para las bandejas No Qx) |
| `#/presupuesto/PPTO-10` | Se resuelve a `…/cotizador` |
| `#/presupuesto/PPTO-10/cotizador[/2]` | Cotizador (opcional: n.º de presupuesto) |
| `#/presupuesto/PPTO-10/vista-previa` | Cotizador con la vista previa abierta |
| `#/presupuesto/PPTO-10/unificacion` | Cotizador con la unificación abierta |
| `#/pendientes`, `#/presupuestos-no-qx` | Pendientes y No Qx |

Al abrir un enlace en una pestaña nueva se pide iniciar sesión (demo) y luego se abre la ruta.
