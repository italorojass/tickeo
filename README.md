# TICKEO

Tickets digitales de cambio y garantia para comercios.

Demos estaticas, sin backend: todo corre en el navegador y los datos
se guardan en `localStorage`. Pensadas para mostrar el producto a
comercios, no para produccion.

## Paginas

| Ruta | Que es |
|---|---|
| `/` | Portada con acceso a las tres demos |
| `/app` | App de tickets: emision en el comercio y billetera del cliente |
| `/panel` | Panel de administracion: lado plataforma y lado comercio |
| `/landing` | Maqueta de la landing de captacion de leads |

## Cuentas de prueba del panel

Contrasena para todas: `demo1234`

| Usuario | Rol |
|---|---|
| `admin@tickeo.cl` | Administracion de la plataforma |
| `dueno@comercio.cl` | Dueno del comercio |
| `jefe@comercio.cl` | Jefe de local |
| `vendedor@comercio.cl` | Vendedor |

Los roles tienen efecto real: un vendedor no puede anular ni modificar
un ticket, y cada intento denegado queda en la auditoria.

## Desarrollo

No hay build. Son cuatro archivos HTML autocontenidos. Para verlos en
local basta con servir la carpeta:

```bash
python3 -m http.server 8000
```

## Despliegue

Vercel, como sitio estatico sin framework. `vercel.json` activa
`cleanUrls`, por eso las rutas funcionan sin la extension `.html`.

## Marca

| Color | Uso |
|---|---|
| `#2340D8` | Azul principal |
| `#EAF2EF` | Hueso, textos y superficies sobre azul |
| `#23C2A2` | Turquesa, ticket de cambio y estados vigentes |
| `#FDC236` | Amarillo, avisos y vencimientos proximos |
| `#F35853` | Coral, acciones destructivas y alertas |
