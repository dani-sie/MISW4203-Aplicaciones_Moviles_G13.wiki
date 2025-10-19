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
2. Los datos provienen del endpoint `GET /:collectorId`.
4. El diseño debe seguir las pautas de Material Design.  
5. Se deben manejar correctamente los estados de carga y error.  

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM.  
- **Componentes:** `RecyclerView`, `CardView`, `ImageView`, `TextView`.  
- **API:** `GET /collectorId` del backend [BackVynils](https://github.com/TheSoftwareDesignLab/BackVynils).  
- **Navegación:** `CollectorDetailFragment`.  
- **Gestión de estado:** `LiveData` + `ViewModel`.  
- **Testing:** unitarios (ViewModel) y de interfaz (Espresso).  

---

## 🧩 Tareas e *issues* asociados

| ID | Tarea | Descripción | Responsable | Estado | Issue |
|----|--------|--------------|--------------|---------|--------|
| HU06-01 | Diseño UI detalle de coleccionista | Crear mockup del detalle mostrando foto, nombre, correo y álbumes. | [Cristian Rubio](https://github.com/cristianrubioa) | 🟡 Pendiente | [Issue #48](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/48) |
| HU06-02| Implementar layout y RecyclerView | Implementar la interfaz del detalle en Android. | [Camilo Rojas](https://github.com/CamiloRojas-96) | 🟡 Pendiente | [Issue #49](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/61) |
| HU06-03| Integrar API GET /:collectorId | Conectar el detalle con el backend y mostrar datos reales. | [David Cruz](https://github.com/dfcruza) | 🟡 Pendiente | [Issue #56](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/56) |
| HU06-04| Pruebas funcionales de listado | Verificar renderizado, scroll, carga de datos y navegación a HU06. | [Santiago Mora](https://github.com/sanmofe) | 🟡 Pendiente | [Issue #54](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/54) |
| HU06-05| Documentar HU05 | Registrar evidencias de diseño, implementación y pruebas en la Wiki. | [Daniel Sierra](https://github.com/dani-sie) | 🟡 Pendiente | [Issue #53](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/issues/53) |

---

## 🔗 Dependencias

- ⬅️ Depende de: [HU05 – Consultar listado de coleccionistas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU05-Consultar-listado-de-coleccionistas) 

---

## 📅 Milestone asociado

🏁 **[Sprint 3 – Funcionalidades avanzadas](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/3)**  
_Fecha estimada de entrega:_ **Semana 8 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá visualizar consultar el detalle de un coleccionista, con información navegable y actualizada del backend sobre los albumes e información del coleccionista como nombre/alias y correo.
Esta HU completa el módulo de exploración social dentro de la app **Vinilos**.

---
