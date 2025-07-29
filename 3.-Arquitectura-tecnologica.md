# Pila Tecnológica – The Alchemist's Folio

La plataforma se construirá sobre una pila tecnológica moderna, robusta y escalable, optimizada para desarrollo ágil y mantenibilidad dentro del ecosistema Laravel.

---

## 🛠️ Backend

### Framework: **Laravel (PHP)**

Se elige por su ecosistema maduro, que incluye:

- ORM **Eloquent** para interacción fluida con la base de datos.
- Sistema de **colas integrado** para tareas asíncronas (como procesamiento OCR).
- Patrón de diseño **MVC** que promueve un código limpio y organizado.

---

## 🗃️ Base de Datos

Se recomienda:

- **MySQL 8+** o **PostgreSQL**  
Ambas ofrecen:

- Excelente rendimiento y confiabilidad.
- Soporte nativo para **tipos de datos JSON**, ideal para almacenar metadatos flexibles (ej. perfiles de sabor).

---

## 🎨 Frontend – Arquitectura Monolítica con TALL Stack

Se adopta un enfoque monolítico con Laravel en su máxima expresión.

- Renderizado de vistas del lado servidor usando **Blade**.
- Interactividad sin complejidad gracias a la **TALL Stack**:

| Componente   | Rol |
|--------------|-----|
| Tailwind CSS | Estilado moderno y eficiente |
| Alpine.js    | Interacciones ligeras en cliente |
| Laravel      | Lógica de negocio y vista |
| Livewire     | Componentes dinámicos con PHP |

### Detalles de Interactividad

- **Livewire** permite componentes reactivos sin escribir JavaScript.
- **Alpine.js** se usa para acciones del cliente como mostrar/ocultar modales o menús desplegables, sin comunicación con el servidor.

---

## 🔗 Servicios Externos Clave

### API de Recetas: **TheCocktailDB**

- Fuente para la población inicial de recetas e ingredientes.

### API de OCR: **OCR.space**

- Integración vía el paquete `cdsmths/laravel-ocr-space`.
- Se elige sobre soluciones autoalojadas como Tesseract por:

  - Simplicidad de integración.
  - Eliminación de dependencias a nivel de servidor.

### API de IA Generativa: **OpenAI (GPT-4o, GPT-3.5-Turbo)**

- Integración usando el paquete `openai-php/laravel`.
- Potencia:

  - El "Laboratorio de Recetas".
  - Procesamiento de texto no estructurado.

---

Esta pila permite una experiencia fluida, escalable y altamente personalizable, alineada con los objetivos estratégicos de la plataforma.