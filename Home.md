# 🎵 Proyecto: Vinilos Mobile – Grupo 13

> Aplicación móvil para la gestión y exploración de álbumes, artistas y coleccionistas de vinilos.  
> Desarrollada en Android Studio (Kotlin/Java) como parte del curso **MISW4203 – Aplicaciones Móviles**.

---

## 🧩 Equipo de trabajo

| Rol / Responsabilidad | Nombre | Correo | GitHub |
|------------------------|---------|---------|---------|
| Líder técnico / Android Dev | **Camilo Rojas** | pc.rojasp1@uniandes.edu.co | [@CamiloRojas-96](https://github.com/CamiloRojas-96) |
| Backend & API integration | **Cristian Rubio** | c.rubioa@uniandes.edu.co | [@cristianrubioa](https://github.com/cristianrubioa) |
| UI / UX Designer | **David Cruz** | df.cruza@uniandes.edu.co | [@dfcruza](https://github.com/dfcruza) |
| QA / Pruebas & Documentación | **Santiago Mora** | s.moraf@uniandes.edu.co | [@sanmofe](https://github.com/sanmofe) |
| Arquitectura / DevOps | **Daniel Sierra** | — | [@dani-sie](https://github.com/dani-sie) |

---

## 📅 Reunión semanal obligatoria

- **Día:** Lunes  
- **Hora:** 6:00 p.m. – 7:00 p.m. (GMT-5, hora Colombia)  
- **Lugar:** Google Meet (enlace compartido en Slack del grupo)  
- **Asistencia:** Obligatoria para todos los miembros  

---

## 🤝 Reglas de trabajo y contrato de equipo

1. Las decisiones se toman por consenso durante la reunión de los lunes.  
2. Las tareas se asignan con base en la carga semanal y especialidad de cada miembro.  
3. Todos los commits deben tener mensajes claros y descriptivos.  
4. Las ramas deben seguir el formato: feature/huXX-nombre-corto, fix/huXX-descripcion
5. Cada PR (Pull Request) debe ser revisado al menos por un miembro distinto al autor.  
6. El tablero de proyecto se actualiza al menos una vez por semana.  
7. Los entregables (Wiki, prototipo, código) deben estar listos antes del domingo 11:59 p.m.  
8. Se documentará cada sprint con acta de reunión o bitácora en `/docs/actas`.

---

## 🗓️ Planeación de Iteraciones (Milestones)

Nuestro proyecto cuenta con tres iteraciones principales (*sprints*) que estructuran el desarrollo del MVP.  

| Sprint | Descripción | Fecha estimada | Enlace |
|--------|--------------|----------------|---------|
| 🏁 **Sprint 1 – Base de la App** | Implementación de HU01–HU02: Catálogo y detalle de álbumes. | Semana 3–4 | [Milestone 1](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/1) |
| ⚙️ **Sprint 2 – Funcionalidades principales** | HU03–HU05: Artistas, coleccionistas y navegación. | Semana 5–6 | [Milestone 2](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2) |
| 🚀 **Sprint 3 – Funcionalidades avanzadas** | HU06–HU08: Comentarios, favoritos y colección. | Semana 7–8 | [Milestone 3](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3) |

---

## 🧾 Backlog de Producto

El backlog de producto está organizado según las **historias de usuario HU01–HU08** seleccionadas del repositorio oficial de *Vinilos Web*.  
Cada HU contiene las tareas técnicas (*issues*) que serán implementadas a lo largo de los tres sprints.

🔗 [Ver tablero completo del proyecto](https://github.com/users/dani-sie/projects/3)

---

### ✅ Historias de usuario del MVP

| ID | Nombre | Resumen | Sprint | Link |
|----|---------|----------|---------|------|
| HU01 | Consultar catálogo de álbumes | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que más me interesan | Sprint 1 | [Ver detalle HU01](#hu01--consultar-catálogo-de-álbumes) |
| HU02 | Consultar la información detallada de un álbum | Como usuario visitante quiero ver el detalle de un álbum para ampliar la información sobre él | Sprint 1 | [Ver detalle HU02](#hu02--consultar-la-información-detallada-de-un-álbum) |
| HU03 | Consultar el listado de artistas | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan | Sprint 2 | [Ver detalle HU03](#hu03--consultar-el-listado-de-artistas) |
| HU04 | Consultar la información detallada de un artista | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él | Sprint 2 | [Ver detalle HU04](#hu04--consultar-la-información-detallada-de-un-artista) |
| HU05 | Consultar listado de coleccionistas | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese | Sprint 2 | [Ver detalle HU05](#hu05--consultar-listado-de-coleccionistas) |
| HU06 | Consultar la información detallada de coleccionista | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales | Sprint 3 | [Ver detalle HU06](#hu06--consultar-la-información-detallada-de-coleccionista) |
| HU07 | Crear un álbum | Como coleccionista quiero agregar un álbum al listado | Sprint 3 | [Ver detalle HU07](#hu07--crear-un-álbum) |
| HU08 | Asociar tracks con un álbum | Como coleccionista quiero agregar tracks a un álbum para actualizar el catálogo | Sprint 3 | [Ver detalle HU08](#hu08--asociar-tracks-con-un-álbum) |
| HU09 | Comentar un álbum | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión | Sprint 3 | [Ver detalle HU09](#hu09--comentar-un-álbum) |
| HU10 | Agregar artistas favoritos | Como coleccionista quiero agregar mis artistas favoritos para que los demás usuarios conozcan mis gustos musicales | Sprint 3 | [Ver detalle HU10](#hu10--agregar-artistas-favoritos) |
| HU11 | Agregar álbum a coleccionista | Como coleccionista quiero agregar un álbum para poder venderlo o intercambiarlo | Sprint 3 | [Ver detalle HU11](#hu11--agregar-álbum-a-coleccionista) |
| HU12 | Agregar músicos a una banda | Como coleccionista quiero agregar músicos a una banda para actualizar su información | Sprint 3 | [Ver detalle HU12](#hu12--agregar-músicos-a-una-banda) |
| HU13 | Crear premios | Como coleccionista quiero crear nuevos premios para poder asociarlos a los artistas | Sprint 3 | [Ver detalle HU13](#hu13--crear-premios) |
| HU14 | Agregar un premio a un artista | Como coleccionista quiero agregar un premio a un artista para actualizar su información | Sprint 3 | [Ver detalle HU14](#hu14--agregar-un-premio-a-un-artista) |
| HU15 | Agregar un álbum a un artista | Como coleccionista quiero agregar un álbum a un artista para actualizar su información | Sprint 3 | [Ver detalle HU15](#hu15--agregar-un-álbum-a-un-artista) |

---

### 🧩 HU01 – Consultar catálogo de álbumes

**Descripción:**  
Como usuario quiero ver el listado de álbumes para explorar la colección disponible en la aplicación móvil.

**Criterios de aceptación:**
- El usuario visualiza todos los álbumes disponibles.  
- Cada álbum muestra: portada, nombre, artista y año.  
- La interfaz sigue las guías de Material Design.  
- La lista permite navegar al detalle de un álbum.  

**Milestone:** [Sprint 1 – Base de la App](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/1)  
**Tablero del proyecto:** [Vinilos Mobile Board](https://github.com/users/dani-sie/projects/3)  

#### 📋 Issues asociados

| Tarea | Responsable | Estado | Etiquetas |
|--------|-------------|--------|------------|
| Definir diseño UI de la pantalla de álbumes | [@CamiloRojas-96](https://github.com/CamiloRojas-96) | To Do | `UX/UI`, `mobile`, `HU01` |
| Implementar RecyclerView para mostrar álbumes | [@dfcruza](https://github.com/dfcruza) | Diseño | `frontend`, `android`, `HU01` |
| Implementar conexión con backend (GET /albums) | [@cristianrubioa](https://github.com/cristianrubioa) | Implementación | `backend`, `android`, `HU01` |
| Validar integración entre UI y backend | [@sanmofe](https://github.com/sanmofe) | Integración | `integration`, `testing`, `HU01` |
| Pruebas funcionales y UI de la vista de álbumes | [@dani-sie](https://github.com/dani-sie) | Pruebas | `QA`, `testing`, `HU01` |
| Documentar HU01 en la Wiki | [@CamiloRojas-96](https://github.com/CamiloRojas-96) | Done | `documentation`, `HU01` |

---

## 🧠 Arquitectura del Proyecto

- **Frontend:** Android Studio (Kotlin / XML)
- **Backend:** API REST disponible en [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils)
- **Diseño:** Figma (prototipo navegable)
- **Control de versiones:** GitHub + GitFlow
- **Gestión ágil:** GitHub Projects (Kanban)

---

## 🎨 Diseño UX/UI

El prototipo de media fidelidad se encuentra disponible en Figma:  
🔗 [Prototipo Figma – Vinilos Mobile](https://www.figma.com/) *(agregar enlace final del wireframe)*

El diseño incluye:
- Navegación entre pantallas (Home, Álbum, Artista, Coleccionista).  
- Elementos gráficos consistentes con Material Design.  
- Componentes reutilizables: Toolbar, CardView, ListItem, Buttons.  
- Transiciones básicas de navegación (FadeIn, Slide).  

---

## 🧮 Estructura del Tablero de Proyecto

Nuestro tablero sigue la estructura solicitada por el enunciado del curso:

| Columna | Descripción |
|----------|--------------|
| **ToDo** | Tareas definidas pero no iniciadas |
| **Diseño** | Tareas de UI/UX, wireframes y mockups |
| **Implementación** | Desarrollo de código (frontend o backend) |
| **Integración** | Unión de componentes y conexión API |
| **Pruebas** | Validación de funcionalidad y calidad visual |
| **Done** | Tareas completadas y verificadas |

📌 [Ver tablero de GitHub Projects](https://github.com/users/dani-sie/projects/3)

---

## 🧾 Entregables del Sprint Inception

- [x] Repositorio público en GitHub  
- [x] Wiki con secciones de Inception y Sprints  
- [x] Backlog con HU01–HU08 y tareas por iteración  
- [x] Tres milestones configurados  
- [x] Tablero con columnas ToDo, Diseño, Implementación, Integración, Pruebas, Done  
- [x] Asignación de issues, responsables y etiquetas  
- [x] Prototipo digital navegable (Figma)  

---

## 🕒 Cronograma General

| Semana | Actividad | Entregable |
|--------|------------|-------------|
| 1–2 | Sprint Inception | Wiki, Backlog, Tablero, Prototipo |
| 3–4 | Sprint 1 | HU01–HU02 implementadas |
| 5–6 | Sprint 2 | HU03–HU05 implementadas |
| 7–8 | Sprint 3 | HU06–HU08 implementadas y entregable final |

---

## 📚 Recursos de referencia

- 🔗 [Repositorio Backend – BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils)  
- 🔗 [Material Design Guidelines](https://dribbble.com/search/material%20design)  
- 🔗 [Ejemplos UI Dribbble](https://dribbble.com/search/mobile%20app)  
- 🔗 [Documentación GitHub Projects](https://docs.github.com/en/issues/organizing-your-work-with-project-boards)  

---

📅 **Última actualización:** _(completa con fecha real de edición)_  
👥 **Equipo:** Grupo 13 – MISW4203 Aplicaciones Móviles – Universidad de los Andes

| ID | Nombre | Link |
|----|---------|------|
| HU01 | Consultar catálogo de álbumes | [Ver detalle](#hu01--consultar-catálogo-de-álbumes) |
| HU02 | Consultar detalle de álbum | [Ver detalle](#hu02--consultar-detalle-de-álbum) |

---

### 🧩 HU01 – Consultar catálogo de álbumes
(… contenido …)

### 🧩 HU02 – Consultar detalle de álbum
(… contenido …)