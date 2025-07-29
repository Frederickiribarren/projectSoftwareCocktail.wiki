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

- Formulario completo para que los usuarios