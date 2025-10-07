# Parcial 2 – Entrega rápida (3 proyectos + Docker + Compose)

Este paquete incluye **3 proyectos** mínimos pero funcionales que consumen la API de Todos:
- API base: `https://todoapitest.juansegaliz.com/Todos`

## Proyectos
1. **proyecto1-html-css-js** → HTML + CSS + JS (puro)
2. **proyecto2-bootstrap-js** → HTML + Bootstrap + JS
3. **proyecto3-tailwind-js** → HTML + Tailwind + JS (CDN)

Cada uno incluye:
- `index.html`, `app.js`
- `Dockerfile`
- `docker-compose.build.yml` (build & run)
- `docker-compose.run.yml` (run de imagen publicada)
- `README.md` con comandos
- Diseño responsive sencillo y limpio

## Orden de trabajo recomendado (rápido)
1. Probar en local (uno por uno) con `python -m http.server 5173` y abrir `http://localhost:5173`
2. Grabar pantallazos para el reporte (listar, crear, ver por ID, actualizar, eliminar)
3. Dockerizar: `docker compose -f docker-compose.build.yml up --build` y probar en `http://localhost:8081`
4. Crear repos en GitHub y subir código
5. Crear repos en DockerHub y publicar imágenes
6. Hacer `docker compose -f docker-compose.run.yml up` apuntando a la imagen de DockerHub
7. Grabar **videito corto** demostrando cada proyecto corriendo con Docker

## Reporte
Incluido archivo `REPORTE.md` con guía de secciones y los pantallazos que debes capturar.

¡Éxitos!
