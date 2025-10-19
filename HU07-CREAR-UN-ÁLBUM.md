**ID:** HU07  
**Nombre:** Crear Un Álbum  
**Sprint:** [Sprint 3 – Funcionalidades avanzadas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)  
**Estado:** 🟡 Planificada  
**Tipo:** Funcional – Frontend / Integración API  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **crear un álbum nuevo** para **ver mis álbumes preferidos en la plataforma**.  
Esta funcionalidad permitirá la creactión del álbum con sus respectivas portadas, nombre del álbum, artista y año. 
Al terminar la creación, el usuario será redirigido a la vista de álbumes (HU01).

---

## 🎯 Criterios de aceptación

1. El usuario puede crear un álbum completando **Nombre**, **Artista** y (opcional) **Año**; al enviar la app realiza `POST /albums`.  
2. Si la creación es exitosa (`200`/`201`), la app muestra un mensaje de éxito y **redirige a la vista de álbumes (HU01)**; en HU01 el álbum recién creado aparece en el listado/cuadrícula.  
3. El formulario valida en cliente: **Nombre** y **Artista** obligatorios; **Año** (si se ingresa) debe ser numérico entre `1900` y `(año actual + 1)`; el botón **Crear** permanece deshabilitado hasta que la validación pase.  
4. Si se añade portada, la app valida formato `JPEG/PNG` y tamaño ≤ **5 MB** y muestra vista previa antes de enviar.  
5. Manejo de errores: `400` → mostrar errores de campo inline; `401` → solicitar inicio de sesión; `5xx`/errores de red → mostrar “Error en el servidor. Reintentar” con opción **Reintentar**.  
6. Si en HU01 no hay álbumes (incluyendo después de un intento fallido de creación), se muestra el mensaje: **“No hay álbumes disponibles”**.  
7. La UI de creación y la navegación deben estar completamente adaptadas a **pantallas móviles Android**, seguir **Material Design** y mantener coherencia visual con HU01 (tarjetas con portada / nombre / artista / año).  
8. `ViewModel` expone estados `loading` / `success` / `error` (LiveData / StateFlow); la vista muestra `ProgressBar` durante la petición; la lista en HU01 no debe tardar más de **3 s** en cargarse bajo una conexión estable.  
9. Pruebas mínimas: tests unitarios (ViewModel) que verifiquen validación, envío y manejo de errores; pruebas UI (Espresso) que cubran el flujo feliz (crear → HU01 → ver álbum) y al menos un caso de error visible.


---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM (Model–View–ViewModel).  
- **Componentes:** `RecyclerView`, `CardView`, `ConstraintLayout`, `ViewModel`, `LiveData`.  
- **Integración:** consumo del backend [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils).  
- **Endpoint:** `POST /albums`.  
- **Gestión de errores:** usar `try/catch` y mostrar `Toast` o `Snackbar` para mensajes de red.  
- **Testing:** pruebas de interfaz con Espresso y de lógica con JUnit.  
- **Diseño UI:** basado en la versión web adaptada a **Material Design Mobile**.  

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|--------|--------------|--------------|---------|--------|
| HU01-01 | Diseño UI en Figma | Crear wireframe navegable de la vista “Creación de álbumes”. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #1](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/28) |
| HU01-02 | Implementar vista XML | Desarrollar layout responsivo con `RecyclerView` y `CardView`. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #2](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/29) |
| HU01-03 | Integrar API `GET /albums` | Conectar la vista con el servicio REST y parsear la respuesta JSON. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #3](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/30) |
| HU01-04 | Pruebas funcionales | Validar carga, scroll y navegación al detalle. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #4](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/31) |
| HU01-05 | Documentación técnica | Describir endpoints, dependencias y decisiones de diseño en la Wiki. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #5](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/32) |

---

## 🔗 Dependencias

- ⬅️ Depende de: [HU01 Consultar catálogo de álbumes](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU01-Consultar-cat%C3%A1logo-de-%C3%A1lbumes)

---

## 📅 Milestone asociado

🏁 **[Sprint 3 – Funcionalidades avanzadas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)**  
_Fecha estimada de entrega:_ **Semana 8 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá crear un álbum en la plataforma,  
permitiendo posteriormente consultar la lista de los álbumes actualizada con el recién creado (HU01).  

---
