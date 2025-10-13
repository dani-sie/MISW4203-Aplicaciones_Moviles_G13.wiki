# 🗺️ Mapa de Navegación de Historias de Usuario

El siguiente diagrama representa la relación entre las **15 Historias de Usuario (HU01–HU15)** 
que componen el MVP de la aplicación móvil.  

Se muestran dos grandes grupos de interacción:
- **Navegación pública (azul):** Acciones disponibles para cualquier visitante.
- **Gestión / Backoffice (violeta):** Funciones exclusivas del coleccionista o administrador.

---

```mermaid
flowchart TD
  %% Estilos de los nodos
  classDef start fill:#FFF9C4,stroke:#FDD835,color:#4E342E
  classDef pub   fill:#E3F2FD,stroke:#90CAF9,color:#0D47A1
  classDef adm   fill:#F3E5F5,stroke:#BA68C8,color:#4A148C

  START([Inicio / App]):::start

  HU01[HU01 · Catálogo de álbumes]:::pub
  HU02[HU02 · Detalle de álbum]:::pub
  HU03[HU03 · Listado de artistas]:::pub
  HU04[HU04 · Detalle de artista]:::pub
  HU05[HU05 · Listado de coleccionistas]:::pub
  HU06[HU06 · Detalle de coleccionista]:::pub
  HU07[HU07 · Crear álbum]:::adm
  HU08[HU08 · Asociar tracks a álbum]:::adm
  HU09[HU09 · Comentar álbum]:::pub
  HU10[HU10 · Agregar artistas favoritos]:::pub
  HU11[HU11 · Agregar álbum a coleccionista]:::adm
  HU12[HU12 · Agregar músicos a una banda]:::adm
  HU13[HU13 · Crear premios]:::adm
  HU14[HU14 · Agregar premio a artista]:::adm
  HU15[HU15 · Agregar álbum a artista]:::adm

  %% Navegación pública
  subgraph Publico["Navegación pública"]
    HU01 -->|ver detalle| HU02
    HU03 -->|ver detalle| HU04
    HU05 -->|ver perfil| HU06
    HU02 -->|comentar| HU09
    HU04 -->|favoritos| HU10
  end

  %% Backoffice / gestión
  subgraph Gestion["Gestión / Backoffice"]
    HU01 -->|CTA crear álbum| HU07
    START --> HU07
    HU02 -->|gestionar tracks| HU08
    HU06 -->|añadir a mi colección| HU11
    HU04 -->|agregar músicos| HU12
    START --> HU13
    HU04 -->|asignar premio| HU14
    HU14 -->|si falta premio →| HU13
    HU04 -->|asociar álbum existente| HU15
    HU02 -->|asociar a artista| HU15
  end

  %% Inicio
  START --> HU01
  START --> HU03
  START --> HU05

  %% Retornos
  HU09 -->|volver| HU02
  HU10 -->|volver| HU04
  HU08 -->|volver| HU02
  HU11 -->|volver| HU06
  HU12 -->|volver| HU04
  HU14 -->|volver| HU04
  HU15 -->|volver| HU04
  HU07 -->|volver| HU01
