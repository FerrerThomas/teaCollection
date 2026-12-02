# 🍵 Tea Collection

Es la web de una casa de tés en hebras de La Plata. Muestra el catálogo de tés (verde con jazmín, manzanilla con miel, rooibos, chai...), cada uno con su precio, beneficios e ingredientes, y te deja consultar directo por WhatsApp.

👉 **Mirala acá:** https://tea-collection-la-plata.vercel.app

## Capturas

| Inicio | Catálogo |
|---|---|
| ![Inicio](docs/capturas/inicio.png) | ![Catálogo de productos](docs/capturas/productos.png) |
| **Ficha de un té** | **Contacto** |
| ![Detalle de un producto](docs/capturas/detalle.png) | ![Contacto](docs/capturas/contacto.png) |

## ¿Qué tiene?

- **Inicio** con un carrusel de fotos y los productos destacados.
- **Catálogo** con todos los tés y su precio.
- **Ficha de cada té**: descripción, beneficios, ingredientes y botón para consultar por WhatsApp con el nombre del producto ya escrito.
- **Quiénes somos**, con la historia del local.
- **Contacto**: dirección, teléfono, WhatsApp y un formulario.

Los productos están cargados a mano en `lib/products.ts`, así que no hace falta base de datos.

## ¿Con qué está hecho?

- **Next.js + React**, con **Tailwind** y componentes de **shadcn/ui**
- Deploy en **Vercel**

## Correrla en tu compu

```bash
npm install
npm run dev
```

Y abrís http://localhost:3000.
