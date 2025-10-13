# 🧩 HU03 – Consultar el listado de artistas

**ID:** HU03  
**Nombre:** Consultar el listado de artistas  
**Sprint:** [Sprint 2 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2)  
**Estado:** 🟡 Planificada  
**Tipo:** Funcional – Frontend / Integración API  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **ver el listado de artistas** para **escoger los que más me interesan**.  
Esta vista permitirá navegar entre los artistas registrados en el sistema, mostrando su nombre, género y una imagen representativa.  
El usuario podrá hacer clic sobre un artista para ver su información completa (HU04).

---

## 🎯 Criterios de aceptación

1. El usuario accede al listado de artistas desde el menú o la barra inferior.  
2. La pantalla muestra una lista de artistas con imagen, nombre y género musical.  
3. El contenido se obtiene del endpoint `GET /performers`.  
4. Se debe manejar correctamente el estado de carga (`ProgressBar`) y error (`Snackbar`).  
5. Al seleccionar un artista, se navega al detalle (HU04).  
6. El diseño debe seguir las pautas de **Material Design** y mantener coherencia visual con el resto de la app.  
7. Debe funcionar tanto en orientación vertical como horizontal.  

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM (Model–View–ViewModel).  
- **Componentes:** `RecyclerView` con `CardView` para cada artista.  
- **API:** Consumo del endpoint `GET /performers` del backend [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils).  
- **Navegación:** clic en tarjeta → `ArtistDetailFragment` (HU04).  
- **Gestión de estado:** `LiveData` y `ViewModel`.  
- **Pruebas:** Unit tests con JUnit y UI tests con Espresso.  

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|--------|--------------|--------------|---------|--------|
| UI05 | Diseño UI listado de artistas | Crear mockup del listado de artistas (imagen, nombre, género) en Figma. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #38](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/38) |
| UI06 | Implementar vista XML y RecyclerView | Crear el layout XML con `RecyclerView` y `CardView` para mostrar artistas. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #39](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/39) |
| API03 | Integrar API `GET /performers` | Conectar la vista con el endpoint de artistas y mostrar datos dinámicos. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #40](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/40) |
| TEST03 | Pruebas funcionales de listado | Probar carga de datos, renderizado de tarjetas y navegación hacia HU04. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #41](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/41) |
| DOC03 | Documentar HU03 | Registrar el diseño, flujo, endpoints y evidencia en la Wiki. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #42](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/42) |

---

## 🔗 Dependencias

- ⬅️ Depende de: [HU01 – Consultar catálogo de álbumes](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU01-Consultar-catálogo-de-álbumes)  
- ➡️ Precede a: [HU04 – Consultar detalle de artista](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU04-Consultar-el-detalle-de-un-artista)  

---

## 📅 Milestone asociado

🏁 **[Sprint 2 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2)**  
_Fecha estimada de entrega:_ **Semana 5 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá visualizar una lista de artistas clara y organizada, con información básica (nombre, género e imagen),  
y podrá navegar hacia su detalle individual.  
Esta historia construye la base del módulo de artistas en la app móvil **Vinilos**.

---
