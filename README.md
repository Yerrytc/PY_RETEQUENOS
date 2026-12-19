# Proyecto Retequeños

## Integrantes

- Tarqui Collatupa, Yerry Maycol.
- Flores Chino, Milton H.
- Hinojosa Calloapaza, Kevin Elvis.
- Zeballos Pinto, Gerald Deybi.
- Cutipa Flores, Arturo Sebastian.

## Información académica

- **Curso:** Programación Web I.
- **Entrega:** Proyecto Retequeños - Versión 3.
- **Año:** 2026.

Proyecto académico desarrollado para el curso **Programación Web I**. Retequeños es un sistema multicanal de pedidos y gestión comercial para un restaurante, diseñado para integrar la atención al cliente, la operación de cocina, el seguimiento de pedidos y la automatización de mensajes.

## Descripción

La solución reúne en un solo ecosistema una tienda web, una aplicación móvil PWA, un panel administrativo y un tablero KDS para cocina. También incorpora un flujo de pedidos por WhatsApp y automatizaciones con n8n para apoyar la coordinación y el despacho.

## Funcionalidades principales

- Catálogo web de productos, promociones y personalización de pedidos.
- Carrito de compras y registro de pedidos con confirmación por WhatsApp.
- Aplicación móvil PWA para clientes.
- Panel administrativo con control de pedidos, usuarios, caja y catálogo.
- Monitor KDS para cocina y seguimiento del estado de cada pedido.
- Dashboard con métricas, reportes y exportación de información.
- Automatización de mensajes y despacho mediante n8n.
- Persistencia de datos y soporte para despliegue con Supabase/PostgreSQL.

## Tecnologías utilizadas

- React, TypeScript, Vite, Tailwind CSS y Zustand.
- Node.js y API REST.
- Supabase y PostgreSQL.
- n8n y WhatsApp.
- HTML, CSS y JavaScript.

## Contenido del repositorio

- [`Codigo_U3-TARQUI-FLORES-HINOJOSA-ZEBALLOS-CUTIPA/`](./Codigo_U3-TARQUI-FLORES-HINOJOSA-ZEBALLOS-CUTIPA/): código fuente, configuración, pruebas y documentación técnica del sistema.
- [`Documentacion_U3-TARQUI-FLORES-HINOJOSA-ZEBALLOS-CUTIPA/`](./Documentacion_U3-TARQUI-FLORES-HINOJOSA-ZEBALLOS-CUTIPA/): informes académicos de factibilidad, visión, requisitos, arquitectura y proyecto final.
- [`PPT_RETEQUEÑOS.pdf`](./PPT_RETEQUEÑOS.pdf): presentación del proyecto.
- [`VIDEO DEL PROYECTO_RETEQUEÑOS.mp4`](<./VIDEO DEL PROYECTO_RETEQUEÑOS.mp4>): demostración del funcionamiento del sistema.

## Ejecución

Las instrucciones completas para instalar, compilar y ejecutar cada módulo se encuentran en el [README del código](./Codigo_U3-TARQUI-FLORES-HINOJOSA-ZEBALLOS-CUTIPA/README.md).

Para compilar la tienda web:

```bash
cd Codigo_U3-TARQUI-FLORES-HINOJOSA-ZEBALLOS-CUTIPA/web
npm install
npm run build
```

En Windows también se incluyen accesos directos `.cmd` para iniciar la web, la aplicación móvil y la suite de pruebas.
