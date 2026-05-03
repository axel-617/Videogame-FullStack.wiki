# Videogames

Documentación de los endpoints relacionados con la entidad `videogames`.

## GET /videogames

Devuelve la lista completa de videojuegos registrados.

### Respuesta de ejemplo

```json
[
  {
    "id": 1,
    "title": "Diablo IV",
    "price": 69.99,
    "image": "https://ejemplo.com/diablo4.jpg",
    "category_id": 1,
    "developer_id": 2
  },
  {
    "id": 2,
    "title": "Super Mario Odyssey",
    "price": 59.99,
    "image": "https://ejemplo.com/mario.jpg",
    "category_id": 3,
    "developer_id": 1
  }
]
```

### Respuesta correcta

- Código: `200 OK`

---

## GET /videogames/:id

Devuelve un videojuego concreto a partir de su id.

### Parámetros de ruta

- `id` → identificador del videojuego

### Ejemplo

`GET /videogames/1`

### Respuesta de ejemplo

```json
{
  "id": 1,
  "title": "Diablo IV",
  "price": 69.99,
  "image": "https://ejemplo.com/diablo4.jpg",
  "category_id": 1,
  "developer_id": 2
}
```

### Respuesta correcta

- Código: `200 OK`

---

## POST /videogames

Crea un nuevo videojuego.

### Body

```json
{
  "title": "Final Fantasy X",
  "price": 59.99,
  "image": "https://ejemplo.com/ffx.jpg",
  "category_id": 1,
  "developer_id": 1
}
```

### Respuesta de ejemplo

```json
{
  "id": 3,
  "title": "Final Fantasy X",
  "price": 59.99,
  "image": "https://ejemplo.com/ffx.jpg",
  "category_id": 1,
  "developer_id": 1
}
```

### Respuesta correcta

- Código: `201 Created`

---

## PUT /videogames/:id

Actualiza un videojuego existente a partir de su id.

### Parámetros de ruta

- `id` → identificador del videojuego

### Body

```json
{
  "title": "Minecraft",
  "price": 59.99,
  "image": "https://ejemplo.com/minecraft.jpg",
  "category_id": 2,
  "developer_id": 3
}
```

### Ejemplo

`PUT /videogames/1`

### Respuesta de ejemplo

```json
{
  "id": 1,
  "title": "Minecraft",
  "price": 59.99,
  "image": "https://ejemplo.com/minecraft.jpg",
  "category_id": 2,
  "developer_id": 3
}
```

### Respuesta correcta

- Código: `200 OK`

---

## DELETE /videogames/:id

Elimina un videojuego existente a partir de su id.

### Parámetros de ruta

- `id` → identificador del videojuego

### Ejemplo

`DELETE /videogames/1`

### Respuesta de ejemplo

```json
{
  "message": "Videojuego eliminado correctamente"
}
```

### Respuesta correcta

- Código: `200 OK`

---

## GET /videogames/filter

Permite buscar videojuegos por nombre y filtrarlos por categoría y/o por desarrolladora.

### Parámetros de consulta

- `title` → filtra por título
- `category_id` → filtra por categoría
- `developer_id` → filtra por desarrolladora

### Ejemplo

`GET /videogames/filter?title=final&category_id=2&developer_id=2`

### Respuesta de ejemplo

```json
[
  {
    "id": 4,
    "title": "Final Fantasy VII Remake",
    "price": 69.99,
    "image": "https://ejemplo.com/ff7r.jpg",
    "category_id": 2,
    "developer_id": 2
  }
]
```

### Respuesta correcta

- Código: `200 OK`

### Notas

- `title` es obligatorio y debe tener entre 2 y 150 caracteres.
- `price` es obligatorio y debe ser un número mayor que 0.
- `image` es opcional, pero si se envía debe ser una URL válida.
- `category_id` es obligatorio y debe ser un entero mayor que 0.
- `developer_id` es obligatorio y debe ser un entero mayor que 0.