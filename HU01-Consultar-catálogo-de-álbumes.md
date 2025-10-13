# 🧩 HU01 – Consultar catálogo de álbumes

**ID:** HU01  
**Nombre:** Consultar catálogo de álbumes  
**Sprint:** [Sprint 1 – Catálogo base y vista detalle](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/1)  
**Estado:** 🟢 Planificada  
**Tipo:** Funcional – Frontend  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **navegar el catálogo de álbumes** disponibles para **escoger los que más me interesan**.  
Esta funcionalidad mostrará una cuadrícula o lista con las portadas, nombre del álbum, artista y año.  
Cada elemento permitirá acceder al detalle del álbum (HU02).

---

## 🎯 Criterios de aceptación

1. El usuario puede visualizar un listado o cuadrícula de álbumes disponibles.  
2. Cada tarjeta de álbum muestra **portada, nombre, artista y año de lanzamiento**.  
3. Al seleccionar un álbum, se abre la pantalla de detalle del álbum (HU02).  
4. El diseño debe ser completamente **adaptado a pantallas móviles Android**.  
5. Los datos se obtienen mediante una petición al endpoint del backend `GET /albums`.  
6. Si no hay álbumes disponibles, se muestra el mensaje: “No hay álbumes disponibles”.  
7. El diseño debe seguir los principios de **Material Design** y mantener coherencia visual con el resto de la app.  
8. El tiempo de carga de la lista no debe exceder los 3 segundos bajo conexión estable.  

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM (Model–View–ViewModel).  
- **Componentes:** `RecyclerView`, `CardView`, `ConstraintLayout`, `ViewModel`, `LiveData`.  
- **Integración:** consumo del backend [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils).  
- **Endpoint:** `GET /albums`.  
- **Gestión de errores:** usar `try/catch` y mostrar `Toast` o `Snackbar` para mensajes de red.  
- **Testing:** pruebas de interfaz con Espresso y de lógica con JUnit.  
- **Diseño UI:** basado en la versión web adaptada a **Material Design Mobile**.  

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|--------|--------------|--------------|---------|--------|
| UI01 | Diseño UI en Figma | Crear wireframe navegable de la vista “Catálogo de álbumes”. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #1](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/1) |
| UI02 | Implementar vista XML | Desarrollar layout responsivo con `RecyclerView` y `CardView`. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #2](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/2) |
| API01 | Integrar API `GET /albums` | Conectar la vista con el servicio REST y parsear la respuesta JSON. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #3](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/3) |
| TEST01 | Pruebas funcionales | Validar carga, scroll y navegación al detalle. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #4](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/4) |
| DOC01 | Documentación técnica | Describir endpoints, dependencias y decisiones de diseño en la Wiki. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #5](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/5) |

---

## 🔗 Dependencias

- ⬅️ No depende de otras historias.  
- ➡️ Depende de: [HU02 – Consultar detalle de álbum](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU02-Consultar-la-información-detallada-de-un-álbum) para navegación y flujo completo.  

---

## 📅 Milestone asociado

🏁 **[Sprint 1 – Catálogo base y vista detalle](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/1)**  
_Fecha estimada de entrega:_ **Semana 3** del ciclo de desarrollo.  

---

## 🧩 Resultado esperado

Al finalizar esta historia, el usuario podrá ver una lista navegable de álbumes con sus datos principales,  
integrada correctamente con el backend y la navegación hacia HU02.  
El diseño será consistente con la guía de estilos del proyecto y optimizado para dispositivos móviles.

---
