# Developers

Documentación de los endpoints relacionados con la entidad `developers`.

## GET /developers

Devuelve la lista completa de desarrolladoras registradas.

### Respuesta de ejemplo

```json
[
  {
    "id": 1,
    "name": "Nintendo",
    "country": "Japón"
  },
  {
    "id": 2,
    "name": "Ubisoft",
    "country": "Francia"
  }
]
```

### Respuesta correcta

- Código: `200 OK`

---

## GET /developers/:id

Devuelve una desarrolladora concreta a partir de su id.

### Parámetros de ruta

- `id` → identificador de la desarrolladora

### Ejemplo

`GET /developers/1`

### Respuesta de ejemplo

```json
{
  "id": 1,
  "name": "Nintendo",
  "country": "Japón"
}
```

### Respuesta correcta

- Código: `200 OK`

---

## POST /developers

Crea una nueva desarrolladora.

### Body

```json
{
  "name": "Capcom",
  "country": "Japón"
}
```

### Respuesta de ejemplo

```json
{
  "id": 3,
  "name": "Capcom",
  "country": "Japón"
}
```

### Respuesta correcta

- Código: `201 Created`

---

## PUT /developers/:id

Actualiza una desarrolladora existente a partir de su id.

### Parámetros de ruta

- `id` → identificador de la desarrolladora

### Body

```json
{
  "name": "Square Enix",
  "country": "Japón"
}
```

### Ejemplo

`PUT /developers/1`

### Respuesta de ejemplo

```json
{
  "id": 1,
  "name": "Square Enix",
  "country": "Japón"
}
```

### Respuesta correcta

- Código: `200 OK`

---

## DELETE /developers/:id

Elimina una desarrolladora existente a partir de su id.

### Parámetros de ruta

- `id` → identificador de la desarrolladora

### Ejemplo

`DELETE /developers/1`

### Respuesta de ejemplo

```json
{
  "message": "Desarrolladora eliminada correctamente"
}
```

### Respuesta correcta

- Código: `200 OK`

### Validaciones

- `name` es obligatorio y debe tener entre 2 y 100 caracteres.
- `country` es obligatorio y debe tener entre 2 y 100 caracteres.