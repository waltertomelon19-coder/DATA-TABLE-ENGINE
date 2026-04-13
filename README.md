# Data-Table Engine

Aplicación web interactiva para cargar, visualizar y manipular conjuntos de datos JSON en tiempo real.

---

## Tabla de contenidos

- [Descripción general](#descripción-general)
- [Módulos implementados](#módulos-implementados)
- [Lógica de ordenamiento (Sort)](#lógica-de-ordenamiento-sort)
  - [Función `sortRows`](#función-sortrows)
  - [Comparador genérico](#comparador-genérico)
  - [Integración con el estado](#integración-con-el-estado)
  - [Renderizado del encabezado](#renderizado-del-encabezado)
  - [Flujo completo](#flujo-completo)
- [Tecnologías utilizadas](#tecnologías-utilizadas)

---

## Descripción general

Data-Table Engine permite cargar un archivo `.json` o usar un set de datos de prueba (20 estudiantes), y sobre esa tabla realizar búsqueda en tiempo real, ordenamiento por columna, edición inline de celdas y cálculo automático de agregados (promedio / suma) mediante `reduce`.

---

## Módulos implementados

| Módulo | Descripción |
|---|---|
| **Carga** | Archivo JSON externo o set de prueba predefinido |
| **Búsqueda** | Filtro full-text en tiempo real con `filter` + `some` |
| **Ordenamiento** | Click en encabezado: ascendente / descendente |
| **Agregados** | Fila de totales calculada con `reduce` |
| **Edición inline** | Doble clic en celda activa edición directa |

---

## Lógica de ordenamiento (Sort)

El ordenamiento es **no destructivo**: nunca muta el array original del estado. Toda la lógica vive en una función pura y el resultado se recalcula en cada render.

### Función `sortRows`

```js
const sortRows = (rows, key, ascending) => {
  if (!key) return rows;

  return [...rows].sort((a, b) => {
    const [va, vb] = [a[key], b[key]];

    const cmp =
      typeof va === 'number' && typeof vb === 'number'
        ? va - vb
        : String(va).localeCompare(String(vb));

    return ascending ? cmp : -cmp;
  });
};
```

**Parámetros:**

- `rows` — array de objetos con `_id` inyectado
- `key` — nombre de la columna a ordenar (string)
- `ascending` — `true` para A→Z / menor→mayor, `false` para el inverso

**Retorna:** un nuevo array ordenado. El original no se modifica.

---

### Comparador genérico

El comparador dentro de `.sort()` maneja dos tipos de dato automáticamente:

```js
const cmp =
  typeof va === 'number' && typeof vb === 'number'
    ? va - vb                          // numérico: resta directa
    : String(va).localeCompare(String(vb)); // texto: respeta acentos y ñ
```

- **Columnas numéricas** (`edad`, `nota`, `asistencia`): se comparan con resta aritmética `va - vb`, lo que produce `-1 / 0 / 1` correcto para `.sort()`.
- **Columnas de texto** (`nombre`, `carrera`): se usa `localeCompare` que respeta caracteres especiales del español (tildes, ñ) sin necesidad de normalización manual.

La dirección se aplica al final multiplicando el signo:

```js
return ascending ? cmp : -cmp;
```

Invertir el signo invierte el orden sin duplicar la lógica de comparación.

---

### Integración con el estado

El estado del sort vive en el objeto `state` del módulo `Engine`:

```js
let state = {
  rows:    [],
  sortKey: null,   // columna activa, null = sin orden
  sortAsc: true,   // dirección actual
  query:   '',
  edited:  new Set(),
};
```

Cuando el usuario hace clic en un encabezado se llama `Engine.sort(key)`:

```js
sort(key) {
  setState({
    sortKey: key,
    sortAsc: state.sortKey === key ? !state.sortAsc : true,
  });
},
```

La lógica de toggle es:
- Si `key` es la misma columna que ya está activa → invierte `sortAsc`.
- Si es una columna diferente → reinicia a `sortAsc: true` (siempre empieza ascendente).

`setState` hace spread inmutable del estado anterior y dispara `render()`:

```js
const setState = (patch) => {
  state = { ...state, ...patch };
  render();
};
```

---

### Renderizado del encabezado

La función `renderHeader` usa `.map()` para construir los `<th>` y aplica una clase CSS (`asc` o `desc`) a la columna activa:

```js
const renderHeader = (keys, sortKey, sortAsc) =>
  '<tr>' + keys.map(k => {
    const cls = sortKey === k ? (sortAsc ? 'asc' : 'desc') : '';
    return `<th class="${cls}" onclick="Engine.sort('${k}')">${k}</th>`;
  }).join('') + '</tr>';
```

Las clases se usan en CSS con `::after` para mostrar el indicador visual sin agregar elementos extra al DOM:

```css
thead th.asc::after  { content: " ↑"; color: #a78bfa; }
thead th.desc::after { content: " ↓"; color: #a78bfa; }
```

---

### Flujo completo

```
click en <th>
    │
    ▼
Engine.sort(key)
    │
    ├─ ¿misma columna? → invertir sortAsc
    └─ ¿columna nueva? → sortAsc = true
    │
    ▼
setState({ sortKey, sortAsc })
    │
    ▼
render()
    │
    ├─ filterRows(rows, query)   ← .filter() + .some()
    │
    ├─ sortRows(filtered, sortKey, sortAsc)  ← .sort() puro
    │
    ├─ computeAggregates(visible, keys)      ← .reduce()
    │
    └─ renderHeader / renderRow / renderFooter  ← .map()
```

Cada vez que se re-renderiza, `sortRows` recibe el array ya filtrado por `filterRows`, por lo que el orden siempre se aplica sobre los resultados visibles — no sobre el dataset completo.

---

## Tecnologías utilizadas

- **HTML / CSS** — sin frameworks. Glassmorphism con `backdrop-filter` y blobs animados con `@keyframes`.
- **JavaScript ES6+** — módulo IIFE con estado inmutable, funciones puras (`filter`, `map`, `reduce`, `sort`), arrow functions, destructuring, spread operator y template literals.
- **Sin dependencias externas** — cero librerías, cero bundlers.
