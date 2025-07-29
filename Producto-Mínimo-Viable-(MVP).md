# 📌 Alcance del MVP

El MVP se centrará en entregar el núcleo de la propuesta de valor de forma rápida y eficiente, permitiendo validar las hipótesis clave con usuarios reales.

---

## 🎯 Requisitos Funcionales del MVP

### `RF-MVP-01`: Autenticación y Gestión de Usuarios

- Registro estándar (**email/contraseña**)
- Inicio de sesión
- Perfil de usuario básico

---

### `RF-MVP-02`: Gestión de Inventario (Básica)

- Los usuarios seleccionan los ingredientes que poseen desde una **lista maestra**
- Agregan los ingredientes a su **"bar" personal**

---

### `RF-MVP-03`: Población Inicial de Datos

- Script de importación para poblar tablas de **recetas** e **ingredientes**
- Fuente: API de **TheCocktailDB**

---

### `RF-MVP-04`: Recetario Básico

- Visualización de las recetas importadas
- Búsqueda por **nombre** e **ingrediente**

---

### `RF-MVP-05`: Motor de Sugerencias (Nivel 1)

Implementación de dos filtros clave:

1. Mostrar recetas que se pueden preparar con el **100% de los ingredientes del usuario**
2. Mostrar recetas que **solo requieren un ingrediente adicional**  
   > Inspirado en funcionalidades valoradas en apps como *My Cocktail Bar* y *Cocktail Party*

---

### `RF-MVP-06`: Registro de Recetas (Manual)

- Formulario completo que permite a los usuarios **introducir sus propias recetas**
- Campos sugeridos: nombre, ingredientes, preparación, categoría, imagen opcional

---

### `RF-MVP-07`: Registro de Recetas (OCR – Nivel 1)

- Inspirado en aplicaciones como *CookBook*
- Flujo básico:

  1. El usuario **sube una imagen** (foto de receta escrita o impresa)
  2. El sistema **procesa la imagen con OCR.space**
     - Se utiliza el paquete `cdsmths/laravel-ocr-space`
  3. Se presenta el **texto extraído** en un **formulario editable**
  4. El usuario revisa, corrige y estructura la receta manualmente antes de guardarla

- Esta funcionalidad combina extracción automática con validación humana para asegurar calidad de los datos