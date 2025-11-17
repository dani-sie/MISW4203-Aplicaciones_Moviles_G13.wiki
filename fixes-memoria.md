### Cambios Aplicados

1. **RetrofitClient.kt** - Reemplazo de getters que creaban nuevas instancias por lazy initialization
2. **VinylHubApplication.kt** - Uso de ImageLoader de Dagger en lugar de crear instancia nueva

---

## Detalles de Cambios

### 1. RetrofitClient.kt

**Archivo:** `android-app/app/src/main/kotlin/com/uniandes/vinylhub/data/remote/RetrofitClient.kt`

**Problema identificado:**
- Los getters `httpClient`, `retrofit`, `albumService`, `artistService`, y `collectorService` creaban nuevas instancias cada vez que se accedía a ellos
- Esto causaba múltiples instancias de `OkHttpClient` y `Retrofit` en memoria, lo que puede llevar a memory leaks y consumo excesivo de recursos

**Severidad:** Alta

**Solución aplicada:**
- Reemplazo de getters por propiedades `lazy` que se inicializan una sola vez
- Esto asegura que solo exista una instancia de cada objeto en memoria

**Código antes:**
```kotlin
private val httpClient: OkHttpClient
    get() {
        val loggingInterceptor = HttpLoggingInterceptor().apply {
            level = HttpLoggingInterceptor.Level.BODY
        }
        
        return OkHttpClient.Builder()
            .addInterceptor(loggingInterceptor)
            .connectTimeout(30, TimeUnit.SECONDS)
            .readTimeout(30, TimeUnit.SECONDS)
            .writeTimeout(30, TimeUnit.SECONDS)
            .build()
    }

private val retrofit: Retrofit
    get() = Retrofit.Builder()
        .baseUrl(BASE_URL)
        .client(httpClient)
        .addConverterFactory(GsonConverterFactory.create())
        .build()

val albumService: AlbumService
    get() = retrofit.create(AlbumService::class.java)
```

**Código después:**
```kotlin
// Fix: Usar lazy initialization para evitar crear múltiples instancias
private val httpClient: OkHttpClient by lazy {
    val loggingInterceptor = HttpLoggingInterceptor().apply {
        level = HttpLoggingInterceptor.Level.BODY
    }
    
    OkHttpClient.Builder()
        .addInterceptor(loggingInterceptor)
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(30, TimeUnit.SECONDS)
        .writeTimeout(30, TimeUnit.SECONDS)
        .build()
}

// Fix: Usar lazy initialization para evitar crear múltiples instancias
private val retrofit: Retrofit by lazy {
    Retrofit.Builder()
        .baseUrl(BASE_URL)
        .client(httpClient)
        .addConverterFactory(GsonConverterFactory.create())
        .build()
}

val albumService: AlbumService by lazy {
    retrofit.create(AlbumService::class.java)
}
```

**Líneas modificadas:** 13-46

---

### 2. VinylHubApplication.kt

**Archivo:** `android-app/app/src/main/kotlin/com/uniandes/vinylhub/VinylHubApplication.kt`

**Problema identificado:**
- Se creaba un nuevo `OkHttpClient` y `ImageLoader` en `onCreate()` de la Application
- Ya existe un `ImageLoader` proporcionado por Dagger a través de `CoilModule` que es singleton
- Esto causaba duplicación de instancias de `OkHttpClient` y `ImageLoader` en memoria

**Severidad:** Media

**Solución aplicada:**
- Uso del `ImageLoader` proporcionado por Dagger a través de `appComponent.imageLoader()`
- Eliminación de la creación manual de `OkHttpClient` e `ImageLoader`
- Eliminación de imports innecesarios

**Código antes:**
```kotlin
override fun onCreate() {
    super.onCreate()

    // Inicializar Coil con OkHttpClient simple
    val okHttpClient = OkHttpClient.Builder()
        .build()

    val imageLoader = ImageLoader.Builder(this)
        .okHttpClient(okHttpClient)
        .build()

    Coil.setImageLoader(imageLoader)
    Log.d("VinylHubApplication", "Coil initialized successfully")
}
```

**Código después:**
```kotlin
override fun onCreate() {
    super.onCreate()

    // Fix: Usar ImageLoader de Dagger en lugar de crear uno nuevo
    // Esto evita crear múltiples instancias de OkHttpClient y ImageLoader
    val imageLoader = appComponent.imageLoader()
    Coil.setImageLoader(imageLoader)
    Log.d("VinylHubApplication", "Coil initialized successfully with Dagger ImageLoader")
}
```

**Líneas modificadas:** 18-24

**Imports eliminados:**
- `import coil.ImageLoader`
- `import okhttp3.OkHttpClient`

---

### Lint Status

**Comando:** Verificación automática de linter

**Resultado:**  Sin errores

**Archivos verificados:**
- `RetrofitClient.kt` - Sin errores
- `VinylHubApplication.kt` - Sin errores

---

## Análisis Adicional

### Problemas NO Encontrados

No se encontraron:
- Fragments con ViewBinding sin limpieza en `onDestroyView()`
- Handlers anónimos capturando Activity
- BroadcastReceivers sin unregister
- SensorListeners sin unregister
- Cursors o SQLiteDatabase sin cerrar
- Streams sin `use {}`
- Timers sin cancelar
- Referencias estáticas a Context/Activity/View

---

## Conclusión

Se aplicaron 2 fixes de memoria de severidad media-alta que previenen la creación de múltiples instancias innecesarias de objetos pesados (`OkHttpClient`, `Retrofit`, `ImageLoader`). Estos cambios mejoran el uso de memoria y previenen potenciales desbordamientos de memoria, creación y uso innecesario de nuevas instancias en la memoria principal.

---