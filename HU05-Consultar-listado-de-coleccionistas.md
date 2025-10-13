**ID:** HU05  
**Nombre:** Consultar listado de coleccionistas  
**Sprint:** [Sprint 2 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2)  
**Estado:** 🟡 Planificada  
**Tipo:** Funcional – Frontend / Integración API  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **consultar el listado de coleccionistas** para **seleccionar el que más me interese**.  
Esta historia mostrará una lista con los coleccionistas registrados en la plataforma, incluyendo su nombre, correo y cantidad de álbumes en su colección.  
Desde aquí se podrá acceder al detalle del perfil del coleccionista (HU06).

---

## 🎯 Criterios de aceptación

1. El usuario puede acceder a la vista de coleccionistas desde el menú o la barra inferior.  
2. La lista muestra cada coleccionista con:
   - Imagen de perfil.  
   - Nombre completo o alias.  
   - Correo electrónico.  
   - Número de álbumes coleccionados.  
3. Los datos provienen del endpoint `GET /collectors`.  
4. Al seleccionar un coleccionista, se navega al detalle (HU06).  
5. El diseño debe seguir las pautas de Material Design.  
6. Se deben manejar correctamente los estados de carga y error.  

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM.  
- **Componentes:** `RecyclerView`, `CardView`, `ImageView`, `TextView`.  
- **API:** `GET /collectors` del backend [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils).  
- **Navegación:** clic en `CollectorItem` → `CollectorDetailFragment` (HU06).  
- **Gestión de estado:** `LiveData` + `ViewModel`.  
- **Testing:** unitarios (ViewModel) y de interfaz (Espresso).  

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|--------|--------------|--------------|---------|--------|
| HU05-01 | Diseño UI listado de coleccionistas | Crear mockup del listado mostrando foto, nombre, correo y álbumes. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #48](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/48) |
| HU05-02| Implementar layout XML y RecyclerView | Implementar la interfaz XML del listado en Android. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #49](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/49) |
| HU05-03| Integrar API GET /collectors | Conectar el listado con el backend y mostrar datos reales. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #50](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/50) |
| HU05-04| Pruebas funcionales de listado | Verificar renderizado, scroll, carga de datos y navegación a HU06. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #51](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/51) |
| HU05-05| Documentar HU05 | Registrar evidencias de diseño, implementación y pruebas en la Wiki. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #52](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/52) |

---

## 🔗 Dependencias

- ⬅️ Depende de: [HU04 – Consultar detalle de artista](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU04-Consultar-la-información-detallada-de-un-artista)  
- ➡️ Precede a: [HU06 – Consultar detalle de coleccionista](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU06-Consultar-detalle-de-coleccionista)  

---

## 📅 Milestone asociado

🏁 **[Sprint 2 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/2)**  
_Fecha estimada de entrega:_ **Semana 6 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá visualizar una lista de coleccionistas clara, navegable y actualizada con los datos del backend,  
permitiendo posteriormente consultar el detalle de cada perfil (HU06).  
Esta HU completa el módulo de exploración social dentro de la app **Vinilos**.

---
