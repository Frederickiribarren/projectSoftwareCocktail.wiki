# 📐Diagrama Entidad-Relación (DER)

Se desarrollará un Diagrama Entidad-Relación visual para representar las relaciones entre las tablas detalladas a continuación. Este DER funcionará como referencia clave para el equipo técnico.

---

# 📘Diccionario de Datos

A continuación, se describe la estructura principal de cada tabla en la base de datos.

---

## 👤 Tabla: `users`

Almacena las cuentas de usuario.

- `id` (PK, BigInt, Unsigned)
- `name` (String)
- `email` (String, Unique)
- `password` (String, Hashed)
- `role` (Enum: 'admin', 'professional', 'hobbyist')
- `created_at`, `updated_at` (Timestamps)

---

## 🍸 Tabla: `ingredients`

Tabla maestra de todos los ingredientes posibles.

- `id` (PK, BigInt, Unsigned)
- `name` (String, Unique) — ej. "Hendrick's Gin"
- `description` (Text, Nullable)
- `is_alcoholic` (Boolean)
- `parent_ingredient_id` (FK a `ingredients.id`, Nullable) — para agrupaciones inteligentes
- `flavor_profile_tags` (JSON, Nullable) — ej. `["juniper", "citrus", "floral"]`
- `source_api_id` (String, Nullable, Index) — ID externo para sincronización con TheCocktailDB

---

## 📖 Tabla: `recipes`

Contiene todas las recetas (sistema + UGC).

- `id` (PK, BigInt, Unsigned)
- `name` (String)
- `instructions` (Text)
- `glass_type` (String, Nullable)
- `garnish` (String, Nullable)
- `image_url` (String, Nullable)
- `user_id` (FK a `users.id`, Nullable)
- `source` (Enum: 'system', 'user_manual', 'user_ocr', 'user_ai_generated')
- `is_private` (Boolean, Default: true)
- `source_api_id` (String, Nullable, Index)

---

## 🧩 Tabla Pivote: `recipe_ingredients`

Relaciona recetas con ingredientes y especifica cantidades.

- `id` (PK)
- `recipe_id` (FK a `recipes.id`, On-Delete: Cascade)
- `ingredient_id` (FK a `ingredients.id`, On-Delete: Restrict)
- `amount` (Decimal)
- `unit` (String) — ej. `'ml'`, `'oz'`, `'dash'`, `'leaf'`

---

## 🧃 Tabla: `inventories`

Representa el "bar" de cada usuario.

- `id` (PK)
- `user_id` (FK a `users.id`)
- `ingredient_id` (FK a `ingredients.id`)
- `in_stock` (Boolean, Default: true)
- `quantity_ml` (Integer, Nullable)
- `Constraint`: `Unique(user_id, ingredient_id)`

---

## ⭐ Tabla Pivote: `user_favorites`

Recetas favoritas por usuario.

- `user_id` (FK a `users.id`)
- `recipe_id` (FK a `recipes.id`)
- `Primary Key`: `(user_id, recipe_id)`

---

## 📝 Tabla: `user_recipe_notes`

Notas personales por receta.

- `id` (PK)
- `user_id` (FK a `users.id`)
- `recipe_id` (FK a `recipes.id`)
- `note` (Text)
- `created_at`, `updated_at`

---

## 🖼️ Tabla: `ocr_jobs`

Gestión de escaneo asíncrono.

- `id` (UUID, PK)
- `user_id` (FK a `users.id`)
- `status` (Enum: 'pending', 'processing', 'completed', 'failed')
- `original_image_path` (String)
- `raw_result` (JSON, Nullable)
- `error_message` (Text, Nullable)
- `created_at`, `updated_at`
