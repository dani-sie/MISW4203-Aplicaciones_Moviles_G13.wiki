**ID:** HU04  
**Nombre:** Consultar la información detallada de un artista  
**Sprint:** [Sprint 2 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2)  
**Estado:** 🟡 Planificada  
**Tipo:** Funcional – Frontend / Integración API  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **ver el detalle de un artista** para **ampliar la información sobre él**.  
Esta historia muestra la ficha completa de un artista, incluyendo su imagen, nombre, biografía, fecha de nacimiento o creación, álbumes asociados y premios.  

La vista se accede desde el listado de artistas (HU03) al hacer clic en cualquier artista.

---

## 🎯 Criterios de aceptación

1. La vista muestra:
   - Imagen del artista o banda.  
   - Nombre completo.  
   - Descripción o biografía.  
   - Fecha de nacimiento (si es solista) o de creación (si es banda).  
   - Listado de álbumes asociados (nombre, año, sello).  
   - Listado de premios o distinciones.  
2. Los datos se obtienen desde el endpoint `GET /performers/{id}`.  
3. El diseño debe mantener coherencia con la interfaz de detalle de álbum (HU02).  
4. Desde esta vista el usuario puede navegar:
   - Hacia el detalle de un álbum (HU02).  
   - Hacia la lista completa de artistas (HU03).  
5. Debe manejar correctamente estados de carga y error.  

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM.  
- **Componentes:** `ScrollView` + `CardView` + `RecyclerView` (para álbumes y premios).  
- **API:** `GET /performers/{id}` del backend [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils).  
- **Navegación:** desde HU03 (`ArtistListFragment`) → `ArtistDetailFragment`.  
- **Gestión de estado:** `ViewModel` + `LiveData`.  
- **Testing:** unit tests (ViewModel) y UI tests (navegación y renderizado).  

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|--------|--------------|--------------|---------|--------|
| HU04-01| Diseño UI detalle artista | Crear mockup detallado del perfil de artista con secciones de álbumes y premios. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #43](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/43) |
| HU04-02| Implementar layout XML de detalle | Implementar vista XML con scroll y secciones colapsables. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #44](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/44) |
| HU04-03| Integrar API GET /performers/{id} | Conectar la vista al backend y mostrar datos reales. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #45](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/45) |
| HU04-04| Pruebas funcionales de detalle | Verificar renderizado de datos, navegación a álbum y errores. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #46](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/46) |
| HU04-05| Documentar HU04 | Actualizar Wiki con evidencias del diseño y funcionalidad. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #47](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/47) |

---

## 🔗 Dependencias

- ⬅️ Depende de: [HU03 – Consultar listado de artistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU03-Consultar-el-listado-de-artistas)  
- ➡️ Precede a: [HU05 – Consultar listado de coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU05-Consultar-listado-de-coleccionistas)  

---

## 📅 Milestone asociado

🏁 **[Sprint 2 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2)**  
_Fecha estimada de entrega:_ **Semana 6 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá visualizar un perfil completo del artista con su información detallada, álbumes y premios asociados,  
con navegación fluida hacia otros módulos (álbumes, coleccionistas).  
Esta HU fortalece la experiencia exploratoria del módulo de artistas en la app **Vinilos**.

---
