# Reporte – Parcial 2

**Estudiante:** (tu nombre)  
**Fecha:** (fecha)  
**Proyectos:** 1) HTML+CSS+JS, 2) Bootstrap+JS, 3) Tailwind+JS  
**API:** `https://todoapitest.juansegaliz.com/Todos`

---

## 1. Consumo de APIs
### 1.1 Diferencia entre endpoint y recurso
- **Recurso:** colección o entidad (ej. `/Todos`).
- **Endpoint:** URL específica que expone una acción/operación (ej. `GET /Todos`, `POST /Todos`, `GET /Todos/{id}`, `PUT /Todos/{id}`, `DELETE /Todos/{id}`).

**Pantallazos (tuyos):**
- Swagger con la lista de endpoints
- Código `fetch` en tu frontend

### 1.2 Manejo de JSON en el frontend
- Enviar JSON con `headers: { "Content-Type": "application/json" }` y `body: JSON.stringify(payload)`.
- Recibir JSON con `await res.json()`.

**Pantallazos:** petición `POST`, respuesta `GET`.

### 1.3 Importancia de las APIs
- Integran sistemas heterogéneos, desacoplan frontend/backend, reuso, escalabilidad, etc.

---

## 2. Estilos y diseño web
### 2.1 CSS puro
- Hojas en cascada, selectores, `@media` queries para responsive.

**Pantallazos:** vista móvil y escritorio del Proyecto 1.

### 2.2 Bootstrap
- Grilla (`row`, `col`), componentes, rapidez.

**Pantallazos:** formulario y tabla en Proyecto 2.

### 2.3 Tailwind CSS
- Utilidades por clase, velocidad en prototipado.

**Pantallazos:** formulario y tabla en Proyecto 3.

### 2.4 Reflexión
- Compara productividad, control fino del diseño y curva de aprendizaje.

---

## 3. Programación en JavaScript
### 3.1 Manipulación del DOM
- Llenado de tabla, mensajes de estado.

**Pantallazos:** tabla antes y después de crear/editar.

### 3.2 fetch API
- GET/POST/PUT/DELETE con `fetch` y `async/await`.

**Pantallazos:** consola de red (DevTools) mostrando request/response.

### 3.3 Validaciones en el cliente
- `required` en inputs, verificación simple de `title`.

**Pantallazos:** mensaje de alerta si falta título.

---

## 4. Contenedores y despliegue
### 4.1 ¿Qué es dockerización?
- Empaquetar app + dependencias en una imagen.

### 4.2 Imagen vs contenedor
- Imagen = plantilla inmutable.
- Contenedor = instancia en ejecución.

**Pantallazos:** `docker images`, `docker ps`.

### 4.3 Dockerfile
- Basado en `nginx:alpine`, copia estáticos, expone 80.

**Pantallazos:** tu Dockerfile, site corriendo en `http://localhost:8081`.

### 4.4 DockerHub
- Repositorio público de imágenes. Beneficios: compartir, CI/CD, despliegue fácil.

### 4.5 docker-compose (build y run)
- `docker-compose.build.yml`: construye y corre local.
- `docker-compose.run.yml`: corre imagen de DockerHub.

---

## Links de entrega
- GitHub (1, 2, 3)
- DockerHub (1, 2, 3)
- Video demostración (Drive o YouTube no listado)

