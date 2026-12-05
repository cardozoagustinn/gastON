# gastON

App para llevar tus gastos mes a mes: cuotas de tarjeta, gastos fijos, ingresos y ahorros.
Se instala desde el navegador en Android y en iPhone, funciona sin internet y guarda los datos
solo en el teléfono de cada persona.

**Abrir la app:** https://cardozoagustinn.github.io/gastON/

## Cómo se instala

- **iPhone:** abrí el link en Safari, tocá *Compartir* y después *Agregar a pantalla de inicio*.
- **Android:** abrí el link en Chrome y tocá *Instalar app* (o en el menú ⋮, *Agregar a la pantalla principal*).

## Qué hace

- Anotás un gasto como lo dirías: *"90.000 en Mercado Libre, 6 cuotas sin interés con la Visa"*.
  También se puede dictar con el micrófono.
- Calcula en qué mes cae cada cuota según el cierre de cada tarjeta.
- Muestra cuánto pagás cada mes, qué falta pagar, cuánto te queda de tu ingreso y cuánto ahorraste.
- Moneda a elección: pesos, dólares o euros.

## Tus datos

Todo queda guardado en el dispositivo; no hay cuentas ni servidor. Desde *Ajustes* podés guardar
una copia de seguridad (un archivo .json) y restaurarla en otro teléfono, o exportar todo a Excel.

## Archivos

- `index.html`: la app completa.
- `manifest.webmanifest` y `icons/`: nombre e ícono al instalarla.
- `sw.js`: guarda la app para que abra sin internet.

Se publica con GitHub Pages desde la rama `main`.
