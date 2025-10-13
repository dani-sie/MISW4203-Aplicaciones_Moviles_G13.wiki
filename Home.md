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

