**ID:** HU02  
**Nombre:** Consultar la información detallada de un álbum  
**Sprint:** [Sprint 1 – Catálogo base y vista detalle](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/1)  
**Estado:** 🟢 Planificada  
**Tipo:** Funcional – Frontend / Integración API  

---

## 🧠 Descripción

Como **usuario visitante**, quiero **ver el detalle de un álbum** para **ampliar la información sobre él**.  
Esta pantalla se mostrará al seleccionar un álbum desde el catálogo (HU01) y deberá desplegar su portada, nombre, año, descripción, género, sello discográfico, intérpretes, lista de tracks y comentarios asociados.

---

## 🎯 Criterios de aceptación

1. Al hacer clic en un álbum desde el catálogo (HU01), se abre esta vista de detalle.  
2. La pantalla muestra como mínimo:  
   - Portada del álbum.  
   - Nombre del álbum.  
   - Año de lanzamiento.  
   - Género musical.  
   - Sello discográfico.  
   - Lista de intérpretes (nombres e imágenes).  
   - Lista de tracks con nombre y duración.  
3. El usuario puede desplazarse verticalmente por toda la información.  
4. Si el álbum tiene comentarios, se listan los más recientes (máx. 3).  
5. La pantalla debe incluir un botón para **comentar el álbum (HU09)**.  
6. La información proviene del endpoint `GET /albums/{id}` del backend.  
7. Debe manejar estados de carga (`ProgressBar`) y error (`Snackbar`).  
8. El diseño debe mantener coherencia visual con HU01 y respetar **Material Design**.  

---

## 🧱 Consideraciones técnicas

- **Plataforma:** Android Studio (Kotlin).  
- **Arquitectura:** MVVM (Model–View–ViewModel).  
- **Componentes:** `ScrollView`, `ImageView`, `TextView`, `RecyclerView` (para tracks y comentarios).  
- **API:** consumo de `GET /albums/{id}`.  
- **Gestión de errores:** manejo de estados `Loading`, `Success`, `Error` en `LiveData`.  
- **Navegación:** se recibe el parámetro `albumId` desde HU01 mediante `SafeArgs`.  
- **Diseño UI:** incluir botón “Comentar álbum” con navegación a HU09.  
- **Pruebas:** Unit tests de `AlbumDetailViewModel`, integración con API y UI tests con Espresso.  

---



## 🔗 Dependencias

- ⬅️ Depende de: [HU01 – Consultar catálogo de álbumes](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU01-Consultar-catálogo-de-álbumes)  
- ➡️ Precede a: [HU09 – Comentar un álbum](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/wiki/HU09-Comentar-un-álbum)  

---

## 📅 Milestone asociado

🏁 **[Sprint 1 – Catálogo base y vista detalle](https://github.com/dani-sie/MISW4203-Aplicaciones_Moviles_G13/milestone/1)**  
_Fecha estimada de entrega:_ **Semana 3 del ciclo de desarrollo.**

---

## 🧩 Resultado esperado

El usuario podrá visualizar toda la información de un álbum, con sus intérpretes, tracks y comentarios,  
en una interfaz clara, moderna y adaptada a Android.  
Esta vista conecta el flujo entre HU01 (catálogo) y HU09 (comentarios), completando el núcleo de navegación del MVP.

---
