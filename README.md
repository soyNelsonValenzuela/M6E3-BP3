# M6AE3-ABP3 – Práctica de Formularios Reactivos en Vue.js

Este proyecto corresponde a la actividad **M6AE3-ABP3: Formularios Reactivos con Vue.js**, donde se aplican los conceptos de **data binding**, **reactividad** y **renderización condicional** para construir un formulario funcional, limpio y visualmente profesional.

---

## 🚀 Descripción del proyecto

El objetivo del ejercicio es practicar el uso de **`v-model`**, **propiedades reactivas (`ref`)**, y el manejo de **componentes dinámicos** en Vue 3.  
Se implementan dos secciones principales:

1. **Selección de nivel de estudios** mediante botones de opción (radio).  
2. **Selección de día de la semana** mediante un menú desplegable (select).

Cada elección se refleja inmediatamente en pantalla, demostrando la comunicación bidireccional entre la vista y el modelo de datos.

---

## 🧠 Requerimientos del PDF y cumplimiento

| Requisito del PDF | Cumplimiento | Implementación |
|--------------------|--------------|----------------|
| **4 radios** con un solo `v-model` (`estudios`) | ✅ Cumplido | Cuatro opciones: *Primarios*, *Secundarios*, *Terciarios*, *Universitarios*. |
| **Valor inicial definido en el modelo** (no con `checked`) | ✅ Cumplido | `const estudios = ref('universitarios')`. |
| **Mostrar qué opción está seleccionada** | ✅ Cumplido | `<p>Seleccionado: {{ estudios }}</p>`. |
| **Select con primera opción deshabilitada** | ✅ Cumplido | `<option value="" disabled>Selecciona un día</option>`. |
| **Mostrar día seleccionado** | ✅ Cumplido | `<p>Día seleccionado: {{ dia }}</p>` renderizado condicionalmente. |
| **Uso correcto de `ref` y `v-model`** | ✅ Cumplido | Dos propiedades reactivas: `estudios` y `dia`. |
| **Diseño presentable** | ✅ Cumplido | Hoja de estilos profesional (`main.css`) con tema adaptable claro/oscuro y uso de variables CSS. |

---

## 🧩 Tecnologías utilizadas

- **Vue 3 (Composition API)**
- **Vite** como entorno de desarrollo
- **CSS moderno** con variables y media queries
- **ES Modules**

---

## 🧱 Estructura del proyecto

```
M6AE3-ABP3/
│
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── main.js
    ├── App.vue
    ├── components/
    │   └── Form.vue
    └── assets/
        └── main.css
```

---

## 💡 Descripción del código

### `Form.vue`
- Usa `ref()` para definir los estados `estudios` y `dia`.  
- Implementa `v-model` en radios y select.  
- Muestra dinámicamente los valores seleccionados con interpolación de Vue.  
- Utiliza un ciclo `v-for` para renderizar los radios de forma declarativa.

### `main.css`
- Define variables CSS y temas automáticos claros/oscuros.  
- Estilos responsivos con sombras suaves y esquinas redondeadas.  
- Uso de `accent-color` y `:has()` para resaltar la opción activa.  
- Diseño centrado y accesible, con jerarquía visual clara.

---

## 🧭 Cómo ejecutar el proyecto

1. Instala dependencias:
   ```bash
   npm install
   ```
2. Ejecuta el servidor de desarrollo:
   ```bash
   npm run dev
   ```
3. Abre la URL que aparece en consola (por defecto `http://localhost:5173`).

---

## 🎨 Capturas visuales (sugerido)
> *(Agregar screenshots o GIFs del formulario mostrando las selecciones reactivas).*

---

## 🏁 Conclusión

El proyecto cumple completamente los **requerimientos funcionales y estéticos** del documento oficial del módulo M6AE3-ABP3.  
Demuestra dominio del **data binding bidireccional**, **reactividad**, y una implementación profesional de **UI/UX básica en Vue 3**.

---

### Autor
**Nelson Valenzuela Gómez**  
Desarrollador Full Stack JavaScript · [github.com/soyNelsonValenzuela](https://github.com/soyNelsonValenzuela)
