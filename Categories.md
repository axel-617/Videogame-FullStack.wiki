# Categories

Documentación de los endpoints relacionados con la entidad `categories`.

## GET /categories

Devuelve la lista completa de categorías registradas.

### Respuesta de ejemplo

```json
[
  {
    "id": 1,
    "name": "RPG",
    "description": "Juegos de rol"
  },
  {
    "id": 2,
    "name": "Acción",
    "description": "Videojuegos centrados en combate y dinamismo"
  }
]
```

### Respuesta correcta

- Código: `200 OK`

---

## GET /categories/:id

Devuelve una categoría concreta a partir de su id.

### Parámetros de ruta

- `id` → identificador de la categoría

### Ejemplo

`GET /categories/1`

### Respuesta de ejemplo

```json
{
  "id": 1,
  "name": "RPG",
  "description": "Juegos de rol"
}
```

### Respuesta correcta

- Código: `200 OK`

---

## POST /categories

Crea una nueva categoría.

### Body

```json
{
  "name": "Acción",
  "description": "Videojuegos centrados en combate y dinamismo"
}
```

### Respuesta de ejemplo

```json
{
  "id": 3,
  "name": "Acción",
  "description": "Videojuegos centrados en dinamismo"
}
```

### Respuesta correcta

- Código: `201 Created`

---

## PUT /categories/:id

Actualiza una categoría existente a partir de su id.

### Parámetros de ruta

- `id` → identificador de la categoría

### Body

```json
{
  "name": "RPG",
  "description": "Juegos de rol y progresión de personajes"
}
```

### Ejemplo

`PUT /categories/1`

### Respuesta de ejemplo

```json
{
  "id": 1,
  "name": "RPG",
  "description": "Juegos de rol y progresión de personajes"
}
```

### Respuesta correcta

- Código: `200 OK`

---

## DELETE /categories/:id

Elimina una categoría existente a partir de su id.

### Parámetros de ruta

- `id` → identificador de la categoría

### Ejemplo

`DELETE /categories/1`

### Respuesta de ejemplo

```json
{
  "message": "Categoría eliminada correctamente"
}
```

### Respuesta correcta

- Código: `200 OK`

### Validaciones

- `name` es obligatorio y debe tener entre 2 y 100 caracteres.
- `description` es obligatoria y debe tener entre 3 y 255 caracteres.