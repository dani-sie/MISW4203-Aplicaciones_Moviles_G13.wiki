# **ID:** HU08  
**Nombre:** Asociar tracks con un álbum  
**Sprint:** [Sprint 3 – Funcionalidades avanzadas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)  
**Estado:** 🟡 Planificada  
**Tipo:** Funcional – Frontend / Integración API

---

## 🧠 Descripción

Como **coleccionista**, quiero **agregar tracks a un álbum** para **actualizar el catálogo**.  
La app deberá permitir **(a)** asociar tracks existentes al álbum y **(b)** crear nuevos tracks y asociarlos en el mismo flujo. Además, el usuario podrá **reordenar** los tracks y **eliminar** asociaciones antes de confirmar los cambios.

La acción se inicia desde la **vista de detalle del álbum (HU02)** mediante un botón “**Gestionar tracks**”.

---

## 🎯 Criterios de aceptación

1. Desde el **detalle de un álbum (HU02)**, el usuario puede abrir una pantalla (o bottom sheet) “Gestionar tracks”.  
2. La pantalla muestra la **lista actual de tracks** del álbum (nombre y duración en `mm:ss`).  
3. El usuario puede:  
   3.1. **Buscar y asociar tracks existentes** (autocomplete por nombre).  
   3.2. **Crear un nuevo track** ingresando **Nombre (obligatorio)** y **Duración (opcional)** en formato `mm:ss`.  
   3.3. **Eliminar** un track asociado (sin borrarlo del sistema) antes de confirmar.  
   3.4. **Reordenar** tracks (drag & drop) y persistir el orden.  
4. Validaciones en cliente:  
   - **Nombre** de track obligatorio al crear.  
   - **Duración** (si se ingresa) debe cumplir `mm:ss` con `0 ≤ mm`, `0 ≤ ss < 60`.  
   - **No duplicar** el mismo track en la lista de asociación actual.  
5. Al confirmar, la app **sincroniza** los cambios con el backend (crear los nuevos y asociar todos).  
6. Estados de red y UX:  
   - `Loading` con `ProgressBar` mientras se confirma.  
   - `Success`: Snackbar “Tracks actualizados”. Regresa al detalle de álbum actualizado.  
   - `Error`: mostrar causa (validación 4xx / servidor 5xx / red) con opción **Reintentar**.  
7. El detalle del álbum (HU02) **refleja inmediatamente** la lista y el orden de tracks tras el éxito (actualización de ViewModel / refresh).  
8. Diseño coherente con Material (chips/list items para seleccionados; `TextInputLayout` para crear; `ItemTouchHelper` para reordenar).  
9. **Rendimiento**: búsqueda/autocomplete no debe exceder **500 ms** por consulta bajo conexión estable.

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android (Kotlin).  
- **Arquitectura:** MVVM (Repository + UseCases opcional).  
- **Componentes UI:**  
  - `RecyclerView` (lista de tracks + `ItemTouchHelper` para drag & drop).  
  - `TextInputLayout` + `TextInputEditText` (nuevo track).  
  - `AutoCompleteTextView` / `SearchView` (buscar track existente).  
  - `MaterialButton` (Agregar, Confirmar, Cancelar).  
  - Opción **BottomSheet** para UX compacta.  
- **Gestión de estado:** `LiveData`/`StateFlow` para `list`, `loading`, `error`.  
- **Formateo duración:** utilitario para `mm:ss ↔︎ segundos` (persistir en segundos si el backend lo requiere).  
- **Accesibilidad:** labels, talkback en botones de reorden, áreas táctiles amplias.  
- **Offline-first (opcional):** cola de operaciones para crear/relacionar; mostrar “pendiente de sincronización”.

### 🔌 Endpoints (alineados a BackVynils)

> **Nota:** Ajustar nombres exactamente a BackVynils; si difieren, mapear en el Repository sin cambiar la UI.

- **Obtener tracks del álbum:** `GET /albums/{albumId}` (campo `tracks` en la respuesta).  
- **Buscar tracks existentes:** `GET /tracks?search={query}` (o `GET /tracks` y filtrar en app si no hay búsqueda server-side).  
- **Crear track:** `POST /tracks` → `{ name, duration? }` → devuelve `{ id, ... }`.  
- **Asociar track al álbum:**  
  - **Batch:** `POST /albums/{albumId}/tracks` con `[{trackId, order}]`.  
  - **Una a una:** `POST /albums/{albumId}/tracks/{trackId}` + `PATCH /albums/{albumId}/tracks/order` para reorden.  
- **Eliminar asociación:** `DELETE /albums/{albumId}/tracks/{trackId}`.  
- **Persistir orden:** `PATCH /albums/{albumId}/tracks/order` → cuerpo `[{trackId, order}]`.

> Si BackVynils sólo expone **crear y asociar en un único POST**, consolidar en una llamada:  
> `POST /albums/{albumId}/tracks` con un array que incluya **nuevos** (sin `id`) y **existentes** (`trackId`). El backend devuelve la lista final.

### 🧪 Testing

- **Unit (ViewModel/UseCase):**  
  - Validaciones de nombre/duración y no-duplicados.  
  - Reordenamiento (drag & drop → orden estable).  
  - Flujos `loading/success/error`.  
- **Integration (Repository):**  
  - Simular `POST /tracks`, `POST/DELETE /albums/{id}/tracks`, `PATCH order`.  
  - Errores 400/401/409/5xx.  
- **UI (Espresso):**  
  - Agregar existente, crear nuevo, eliminar, reorden y confirmar.  
  - Estados vacíos y errores visibles.

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|------|-------------|-------------|--------|-------|
| HU08-01 | Diseño UX en Figma | Flujo “Gestionar tracks”: buscar, crear, lista, reorden, confirmar. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | #62 |
| HU08-02 | Layout XML / BottomSheet | Implementar vistas (lista + formulario + búsqueda). | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | #63 |
| HU08-03 | Modelo y utilidades | Entidades `Track`, mapper duración `mm:ss ↔︎ s`, diffutil. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | #64 |
| HU08-04 | Integración API | Crear/Asociar/Eliminar/Reordenar con repositorio y manejo de errores. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | #65 |
| HU08-05 | Estado en ViewModel | Estados `loading/success/error`, lista local y commit final. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | #66 |
| HU08-06 | Pruebas Unit/Integration | ViewModel + Repository (mocks), validaciones y errores. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | #67 |
| HU08-07 | Pruebas UI (Espresso) | Flujo feliz + eliminar + reorden + fallo de red con reintento. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | #68 |
| HU08-08 | Wiki HU08 | Documentar endpoints reales, decisiones y evidencias. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | #69 |

> **Nota:** Reemplazar `#62…#69` por los números reales cuando creen los issues.

---

## 🔗 Dependencias

- ⬅️ Depende de:  
  - [HU02 – Detalle de álbum](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU02-Consultar-la-información-detallada-de-un-álbum) (punto de entrada “Gestionar tracks”).  
- ➡️ Precede / complementa:  
  - [HU09 – Comentar un álbum] (el detalle ya incluirá la nueva lista de tracks).  

---

## 📅 Milestone asociado

🏁 **[Sprint 3 – Funcionalidades avanzadas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)**  
_Fecha estimada de entrega:_ **Semana 8 del ciclo de desarrollo.**

---

## 🔐 Reglas de negocio (si aplica autenticación/roles)

- Sólo **coleccionistas autenticados** pueden modificar los tracks de un álbum.  
- Si el backend está abierto para el curso, mostrar el botón igualmente y manejar la respuesta **401/403** con mensaje y navegación a login (si existe).

---

## 🧩 Resultado esperado

El usuario podrá **gestionar completamente** los tracks de un álbum: **buscar y asociar existentes, crear nuevos, reordenar y eliminar asociaciones** en una experiencia consistente con Material Design.  
Tras confirmar, el **detalle del álbum (HU02)** mostrará la lista y orden actualizados.

---

### 📝 Notas de implementación sugeridas

- **Reorden**: `ItemTouchHelper` con persistencia diferida (solo al confirmar) para evitar múltiples llamadas.  
- **Optimistic UI**: actualizar lista local y revertir si el servidor falla.  
- **Mapper de duración**:  
  - `parse("mm:ss") → totalSegundos`  
  - `format(totalSegundos) → "mm:ss"`  
- **Debounce** para búsqueda (300–400 ms).  
- **Dedupe**: usar `trackId` como clave; para nuevos, asignar un `tempId` local hasta que el backend devuelva el real.
