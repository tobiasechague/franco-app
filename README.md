# App de rutina de entrenamiento

Aplicación web instalable (PWA) con una rutina de entrenamiento personalizada, pensada para usarse desde el celular en el gimnasio.

**Demo:** https://tobiasechague.github.io/franco-app/

## Qué resuelve

Seguir una rutina desde notas del celular o una foto de un papel es incómodo: no se ve el progreso, no se sabe qué toca hoy y se pierde. Esta app presenta la rutina día por día, se instala como una aplicación más del teléfono y funciona sin conexión.

## Funcionalidades

- Rutina estructurada por día, basada en una división PPL / Arnold split
- Instalable en Android (Chrome) y iOS (Safari) desde el navegador, sin pasar por una tienda de aplicaciones
- Funciona sin conexión: el service worker sirve la última versión cacheada
- Actualización automática: al abrirse con internet busca la versión nueva y se actualiza sola, conservando los datos del usuario
- Los datos de progreso se guardan localmente en el dispositivo

## Stack

| Capa | Tecnología |
|---|---|
| Frontend | HTML, CSS y JavaScript sin framework |
| Offline | Service Worker (`sw.js`) |
| Instalación | Web App Manifest (`manifest.webmanifest`) + íconos en varias resoluciones |
| Deploy | GitHub Pages |

## Estructura

```
index.html             Aplicación completa
sw.js                  Service worker: caché y estrategia de actualización
manifest.webmanifest   Metadatos de instalación
icon-*.png             Íconos (180, 192, 512 y maskable 512)
img/                   Imágenes de los ejercicios
```

## Decisiones de diseño

Está construida sin framework y en un solo archivo HTML a propósito: la app tiene un único usuario y un alcance acotado, así que sumar un build step o dependencias habría agregado complejidad sin beneficio. El despliegue es copiar archivos a la rama principal.

## Pendiente

- Sección de alimentación

## Autor

Tobías Echagüe — [github.com/tobiasechague](https://github.com/tobiasechague)
