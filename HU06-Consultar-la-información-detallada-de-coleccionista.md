**ID:** HU06 
**Nombre:** Consultar la información detallada de coleccionista 
**Sprint:** [Sprint 3 – Módulo de artistas y coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)  
**Estado:** 🟡 Planificada  
**Tipo:** Funcional – Frontend / Integración API  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **ver el detalle de un coleccionista** para **conocer sus gustos musicales**.  
Esta historia mostrará el detalle de un coleccionista registrado en la plataforma, incluyendo su nombre, correo y cantidad de álbumes en su colección.

---

## 🎯 Criterios de aceptación

1. El usuario puede acceder al detalle de un coleccionista haciendo click en la imagen de perfil o nombre completo/alias.  
2. Los datos provienen del endpoint `GET /collectors`.
4. El diseño debe seguir las pautas de Material Design.  
5. Se deben manejar correctamente los estados de carga y error.  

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
| HU06-01 | Diseño UI listado de coleccionistas | Crear mockup del listado mostrando foto, nombre, correo y álbumes. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #48](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/48) |
| HU06-02| Implementar layout XML y RecyclerView | Implementar la interfaz XML del listado en Android. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #49](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/49) |
| HU06-03| Integrar API GET /collectors | Conectar el listado con el backend y mostrar datos reales. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #50](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/50) |
| HU06-04| Pruebas funcionales de listado | Verificar renderizado, scroll, carga de datos y navegación a HU06. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #51](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/51) |
| HU06-05| Documentar HU05 | Registrar evidencias de diseño, implementación y pruebas en la Wiki. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #53](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/53) |

---

## 🔗 Dependencias

- ⬅️ Depende de: [HU04 – Consultar detalle de artista](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU04-Consultar-la-información-detallada-de-un-artista)  
- ➡️ Precede a: [HU06 – Consultar detalle de coleccionista](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU06-Consultar-detalle-de-coleccionista)  

---

## 📅 Milestone asociado

🏁 **[Sprint 3 – Funcionalidades avanzadas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)**  
_Fecha estimada de entrega:_ **Semana 8 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá visualizar una lista de coleccionistas clara, navegable y actualizada con los datos del backend,  
permitiendo posteriormente consultar el detalle de cada perfil (HU06).  
Esta HU completa el módulo de exploración social dentro de la app **Vinilos**.

---
