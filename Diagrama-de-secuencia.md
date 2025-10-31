# Diagrama de Secuencia - Vinilos Mobile


```mermaid
sequenceDiagram
    actor Usuario
    participant UI as UI Screen
    participant VM as ViewModel
    participant Repo as Repository
    participant Cache as Memory Cache
    participant Room as Room DB
    participant API as Retrofit API
    participant Backend as Backend REST

    Note over Usuario,Backend: 📱 Escenario 1: Primera carga (Cache vacío)
    
    Usuario->>UI: Abre lista de álbumes
    UI->>VM: Observa Flow<List<Album>>
    VM->>Repo: getAllAlbums()
    
    Repo->>Cache: ¿Datos en memoria?
    Cache-->>Repo: ❌ Vacío
    
    Repo->>Room: getAllAlbums()
    Room-->>Repo: ❌ Vacío
    
    Repo->>API: getAllAlbums()
    API->>Backend: GET /albums
    Backend-->>API: JSON Response
    API-->>Repo: List<Album>
    
    Repo->>Room: insertAlbums(albums)
    Room-->>Repo: ✅ Guardado
    
    Repo->>Cache: Guardar en memoria
    Cache-->>Repo: ✅ Guardado
    
    Repo-->>VM: Flow emite List<Album>
    VM-->>UI: UI se recompone
    UI-->>Usuario: 🎵 Muestra álbumes

    Note over Usuario,Backend: 🔄 Escenario 2: Carga posterior (Cache hit)
    
    Usuario->>UI: Vuelve a lista
    UI->>VM: Observa Flow<List<Album>>
    VM->>Repo: getAllAlbums()
    
    Repo->>Cache: ¿Datos en memoria?
    Cache-->>Repo: ✅ Datos disponibles
    
    Repo-->>VM: Flow emite List<Album>
    VM-->>UI: UI se recompone
    UI-->>Usuario: 🎵 Muestra álbumes (instantáneo)

    Note over Usuario,Backend: 🔍 Escenario 3: Ver detalle
    
    Usuario->>UI: Click en álbum
    UI->>VM: getAlbumById(id)
    VM->>Repo: getAlbumById(id)
    
    Repo->>Cache: albums[id]
    Cache-->>Repo: ✅ Album encontrado
    
    Repo-->>VM: Album con detalles
    VM-->>UI: UI se recompone
    UI-->>Usuario: 📀 Muestra detalle completo

    Note over Usuario,Backend: ♻️ Escenario 4: Refresh manual
    
    Usuario->>UI: Pull to refresh
    UI->>VM: refreshAlbums()
    VM->>Repo: refreshAlbums()
    
    Repo->>API: getAllAlbums()
    API->>Backend: GET /albums
    Backend-->>API: JSON Response
    API-->>Repo: List<Album>
    
    Repo->>Room: deleteAll() + insertAlbums()
    Room-->>Repo: ✅ Actualizado
    
    Repo->>Cache: Actualizar memoria
    Cache-->>Repo: ✅ Actualizado
    
    Repo-->>VM: Flow emite List<Album>
    VM-->>UI: UI se recompone
    UI-->>Usuario: 🎵 Muestra datos actualizados
```



## Notas Importantes

### 🎯 Patrón Single Source of Truth
- El **Repository** es la única fuente de verdad
- La UI **nunca** accede directamente a API o Room
- Todos los datos pasan por el **ViewModel**

### 📊 Casos de Uso Cubiertos
- ✅ Primera carga (sin conexión → error)
- ✅ Carga con caché (instantánea)
- ✅ Refresh manual (pull-to-refresh)
- ✅ Navegación entre pantallas (reutiliza caché)
- ✅ Modo offline (lee desde Room)

---

