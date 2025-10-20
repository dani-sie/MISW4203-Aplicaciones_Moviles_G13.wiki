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
