# Errores y validaciones

Esta página recoge los errores más comunes que puede devolver la API y el comportamiento esperado cuando una petición no puede procesarse correctamente.

## 400 Bad Request

La API devuelve código `400 Bad Request` en dos casos principales:

- Cuando los datos enviados no pasan la validación del backend.
- Cuando se produce una restricción de base de datos (`SQLITE_CONSTRAINT`).

### Error de validación

```json
{
  "message": "Error de validación",
  "errors": [
    {
      "field": "name",
      "message": "El nombre es obligatorio"
    }
  ]
}
```

### Casos habituales de validación

- Campos obligatorios vacíos
- Longitud incorrecta en `name`, `description`, `country` o `title`
- `price` menor o igual que 0
- `image` con formato no válido
- `category_id` o `developer_id` con un valor no numérico o menor o igual que 0

### Error de base de datos

#### Categories

```json
{
  "error": "Error de base de datos",
  "message": "Ya existe una categoría con ese nombre o se ha producido una restricción"
}
```

#### Developers

```json
{
  "error": "Error de base de datos",
  "message": "Ya existe una desarrolladora con ese nombre o se ha producido una restricción"
}
```

#### Videogames

```json
{
  "error": "Error de base de datos",
  "message": "Ya existe un videojuego con ese título o la categoría/desarrolladora no es válida"
}
```

---

## 404 Not Found

Se devuelve cuando el recurso solicitado no existe.

### Ejemplos

```json
{
  "error": "Categoría no encontrada"
}
```

```json
{
  "error": "Desarrolladora no encontrada"
}
```

```json
{
  "error": "Videojuego no encontrado"
}
```

---

## 500 Internal Server Error

Se devuelve cuando se produce un error inesperado en el servidor.

### Ejemplo de respuesta

```json
{
  "error": "mensaje del error"
}
```

El valor exacto de `error` depende del fallo producido en el servidor o en la base de datos.