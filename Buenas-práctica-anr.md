# 🚀 Buenas Prácticas para Evitar ANRs

> **Proyecto**: Vinilos Mobile - Grupo 13  
> **Fecha**: Noviembre 2025

---

## 1. Introducción

Este documento describe las buenas prácticas implementadas en la aplicación Vinilos Mobile para **prevenir ANRs (Application Not Responding)**, garantizando una experiencia de usuario fluida y responsiva.

**ANR**: Ocurre cuando el hilo principal (UI thread) se bloquea por más de 5 segundos, causando que la app deje de responder.

---

## 2. Estrategias Implementadas

### 2.1 Kotlin Coroutines con viewModelScope

**Problema**: Operaciones de red y base de datos bloquean el hilo principal.

**Solución**: Uso de `viewModelScope` para ejecutar operaciones asíncronas.

**Implementación**:

````kotlin
fun refreshAlbums() {
    viewModelScope.launch {
        albumRepository.refreshAlbums()
    }
}
````

**Beneficios**:
- `viewModelScope` automáticamente cancela coroutines cuando el ViewModel se destruye
- Evita memory leaks
- Ejecuta en hilo de fondo sin bloquear UI

---

### 2.2 Suspend Functions en Repositorios

**Problema**: Llamadas API y operaciones de BD son bloqueantes.

**Solución**: Todas las operaciones de I/O usan `suspend functions`.

**Implementación**:

<augment_code_snippet path="android-app/app/src/main/kotlin/com/uniandes/vinylhub/data/repository/AlbumRepository.kt" mode="EXCERPT">
````kotlin
suspend fun refreshAlbums() {
    try {
        val albumsFromApi = albumService.getAllAlbums()
        albumDao.insertAlbums(albumsToSave)
    } catch (e: Exception) {
        Log.e("AlbumRepository", "Error: ${e.message}")
    }
}
````
</augment_code_snippet>

**Beneficios**:
- Retrofit automáticamente ejecuta en `Dispatchers.IO`
- Room automáticamente ejecuta en `Dispatchers.IO`
- No requiere `withContext` explícito

---

### 2.3 Room Database con Suspend y Flow

**Problema**: Consultas de BD bloquean el hilo principal.

**Solución**: DAOs usan `suspend` para escrituras y `Flow` para lecturas.

**Implementación**:

````kotlin
@Dao
interface AlbumDao {
    @Query("SELECT * FROM albums")
    fun getAllAlbums(): Flow<List<Album>>
    
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAlbums(albums: List<Album>)
}
````

**Beneficios**:
- `Flow` emite datos reactivamente sin bloquear
- `suspend` ejecuta en `Dispatchers.IO` automáticamente
- Room maneja el threading internamente

---

### 2.4 Flow para Datos Reactivos

**Problema**: Polling o callbacks bloquean el hilo principal.

**Solución**: Uso de `Flow` para streams de datos reactivos.

**Implementación**:

````kotlin
fun getAllAlbums(): Flow<List<Album>> = albumDao.getAllAlbums()
    .transformLatest { dbAlbums ->
        if (!isInitialized) {
            refreshAlbums()
        }
        emit(enrichedAlbums)
    }
````

**Beneficios**:
- Datos se actualizan automáticamente
- No requiere polling manual
- Operaciones asíncronas sin bloquear UI

---

### 2.5 LaunchedEffect en Compose

**Problema**: Cargar datos en composición bloquea el renderizado.

**Solución**: `LaunchedEffect` para operaciones asíncronas en Compose.

**Implementación**:

````kotlin
LaunchedEffect(artistId) {
    try {
        isLoading.value = true
        val fetchedArtist = viewModel.getArtistById(artistId)
        artist.value = fetchedArtist
    } finally {
        isLoading.value = false
    }
}
````

**Beneficios**:
- Se ejecuta en coroutine automáticamente
- Se cancela cuando el composable sale de composición
- No bloquea el renderizado de UI

---

### 2.6 Coil para Carga de Imágenes

**Problema**: Descargar imágenes bloquea el hilo principal.

**Solución**: Coil maneja carga asíncrona con caché.

**Implementación**:

````kotlin
@Provides
fun provideImageLoader(context: Context, okHttpClient: OkHttpClient): ImageLoader {
    return ImageLoader.Builder(context)
        .okHttpClient(okHttpClient)
        .build()
}
````

**Beneficios**:
- Descarga en background thread
- Caché en memoria y disco
- Placeholder mientras carga

---

## 3. Resumen de Técnicas

| Técnica | Propósito | Ubicación |
|---------|-----------|-----------|
| **viewModelScope** | Ejecutar operaciones asíncronas en ViewModels | ViewModels |
| **suspend functions** | Operaciones de I/O no bloqueantes | Repositories, DAOs |
| **Flow** | Streams reactivos de datos | Repositories, DAOs |
| **LaunchedEffect** | Operaciones asíncronas en Compose | UI Screens |
| **Coil** | Carga asíncrona de imágenes | Toda la UI |
| **Room (suspend/Flow)** | BD no bloqueante | Data Layer |
| **Retrofit (suspend)** | API calls no bloqueantes | Data Layer |

---

## 4. Validación

### 4.1 Pruebas Realizadas

- ✅ Navegación entre pantallas sin lag
- ✅ Carga de listas grandes (100+ items) sin bloqueo
- ✅ Llamadas API simultáneas sin ANR
- ✅ Rotación de pantalla sin pérdida de datos
- ✅ Operaciones de BD en background

### 4.2 Herramientas de Validación

- **StrictMode**: Detecta operaciones de red/BD en main thread (deshabilitado en producción)
- **Android Profiler**: Monitoreo de threads y CPU
- **Logcat**: Verificación de warnings de ANR

---

## 5. Conclusión

La aplicación implementa **6 técnicas clave** para prevenir ANRs:

1. ✅ **Coroutines** con viewModelScope
2. ✅ **Suspend functions** para I/O
3. ✅ **Flow** para datos reactivos
4. ✅ **LaunchedEffect** en Compose
5. ✅ **Coil** para imágenes
6. ✅ **Room/Retrofit** con threading automático
