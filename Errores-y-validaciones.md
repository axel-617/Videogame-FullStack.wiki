# Errores y validaciones

Esta página recoge los errores más comunes que puede devolver la API y el comportamiento esperado cuando una petición no puede procesarse correctamente.

## 400 Bad Request

Se devuelve cuando los datos enviados por el cliente no pasan la validación del backend.

### Ejemplo de respuesta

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

### Casos habituales

- Campos obligatorios vacíos
- Formato incorrecto de datos
- Valores no válidos en el body de la petición

---

## 404 Not Found

Se devuelve cuando el recurso solicitado no existe.

### Ejemplo de respuesta

```json
{
  "message": "Recurso no encontrado"
}
```

### Casos habituales

- Categoría inexistente
- Desarrolladora inexistente
- Videojuego inexistente

---

## 500 Internal Server Error

Se devuelve cuando se produce un error inesperado en el servidor.

### Ejemplo de respuesta

```json
{
  "message": "Error interno del servidor"
}
```

### Casos habituales

- Error de base de datos
- Fallo inesperado en el backend
- Problemas con relaciones entre entidades

---

## Validaciones

La API valida los datos recibidos antes de insertar o actualizar registros en la base de datos.

### Ejemplos de validaciones

- El nombre de una categoría no puede estar vacío
- El nombre de una desarrolladora no puede estar vacío
- El título de un videojuego no puede estar vacío
- El precio de un videojuego debe ser numérico
- `category_id` y `developer_id` deben existir en la base de datos