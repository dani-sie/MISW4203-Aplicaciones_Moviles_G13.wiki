# 📊 Reporte de Perfilamiento - Iteración 2

> **Proyecto**: Vinilos Mobile - Grupo 13  
> **Sprint**: 2  
> **Fecha**: Noviembre 2025  
> **Dispositivo**: Medium Phone API 36 (Android 16)

---

## 1. Objetivo

Analizar el desempeño de la aplicación Vinilos Mobile durante la ejecución de las funcionalidades de Sprint 2, midiendo CPU, memoria y red para identificar posibles optimizaciones.

---

## 2. Configuración del Entorno

| Parámetro | Valor |
|-----------|-------|
| **Dispositivo** | Emulador Medium Phone API 36 |
| **Android Version** | Android 16 (API 36) |
| **RAM** | 2 GB |
| **Herramienta** | Android Profiler (Android Studio) |
| **Duración de sesión** | ~5 minutos |
| **Backend** | https://back-vynils-q6yc.onrender.com |

---

## 3. Escenarios de Prueba

### Escenario 1: Inicio de la Aplicación
- Lanzar app desde cero
- Medir tiempo hasta pantalla Home
- Observar picos de CPU y memoria inicial

### Escenario 2: Navegación a Catálogo de Álbumes (HU01)
- Navegar desde Home a Álbumes
- Cargar lista de álbumes desde API
- Expandir un álbum en la lista

### Escenario 3: Detalle de Álbum (HU02)
- Navegar a detalle de un álbum
- Visualizar tracks del álbum
- Volver a la lista

### Escenario 4: Listado de Artistas (HU03)
- Navegar desde Home a Artistas
- Cargar lista de artistas desde API

### Escenario 5: Detalle de Artista (HU04)
- Navegar a detalle de un artista
- Visualizar álbumes del artista
- Volver a la lista

### Escenario 6: Listado de Coleccionistas (HU05)
- Navegar desde Home a Coleccionistas
- Cargar lista de coleccionistas desde API

### Escenario 7: Detalle de Coleccionista (HU06)
- Navegar a detalle de un coleccionista
- Visualizar álbumes favoritos
- Volver a la lista

---

## 4. Resultados de CPU


**Screenshot 1: CPU durante navegación entre pantallas**

<img width="1920" height="1200" alt="Screenshot from 2025-11-15 00-07-27" src="https://github.com/user-attachments/assets/7f32fcb8-589f-48c4-90ba-c81321a8f80e" />

*Figura 1: Actividad de CPU durante ~57 segundos de uso de la aplicación. Se observan múltiples threads activos (58 threads) con picos de actividad durante la carga de datos y navegación entre pantallas.*

### 4.3 Análisis
- **Observaciones**:
  - La aplicación mantiene ~58 threads activos durante la ejecución
  - Se observan picos de CPU durante la carga de listas (álbumes, artistas, coleccionistas)
  - El uso de CPU es variable pero controlado
  - No se detectan bloqueos prolongados del main thread

- **Picos detectados**:
  - Picos durante llamadas HTTP (carga de datos desde API)
  - Actividad elevada durante renderizado de listas con imágenes
  - Picos breves durante navegación entre pantallas

- **Recomendaciones**:
  - ✅ El uso de coroutines y Dispatchers.IO mantiene el main thread libre
  - ✅ Coil maneja la carga de imágenes de forma eficiente en background
  - Considerar implementar paginación para listas muy largas (si aplica en futuro)

---

## 5. Resultados de Memoria


**Screenshot 1: Memory Profiling - Native Allocations**
<img width="1920" height="1200" alt="Screenshot from 2025-11-15 00-12-24" src="https://github.com/user-attachments/assets/5554cf7f-fb8d-4cfa-891a-a8220250d4c9" />


*Figura 2: Análisis de memoria mostrando allocations y deallocations. Se observa gestión eficiente de memoria con múltiples allocations de tamaños variables (desde 20 KB hasta 975 KB).*

### 5.3 Análisis
- **Observaciones**:
  - La aplicación gestiona memoria de forma eficiente
  - Se observan allocations y deallocations balanceadas
  - Allocations principales relacionadas con carga de imágenes y datos de API
  - Tamaños de allocations: desde ~20 KB hasta ~975 KB (imágenes de álbumes)

- **Memory leaks**:
  - ✅ No se detectaron memory leaks evidentes
  - Las deallocations ocurren correctamente cuando se navega entre pantallas
  - El garbage collector trabaja de forma regular

- **Recomendaciones**:
  - ✅ Coil implementa caché de imágenes eficiente
  - ✅ ViewModels con viewModelScope previenen leaks
  - Continuar monitoreando en sesiones más largas (>10 minutos)

---

## 6. Resultados de Red


**Screenshot 1: System Activities - Display & Lifecycle**
<img width="1920" height="1200" alt="Screenshot from 2025-11-15 00-15-15" src="https://github.com/user-attachments/assets/e9d16bfa-7303-4d09-bfe1-211a9fecc396" />


*Figura 3: Actividades del sistema mostrando frames renderizados y eventos de lifecycle durante ~32 segundos de uso. Se observa renderizado fluido sin frames perdidos significativos.*

### 6.3 Análisis
- **Observaciones**:
  - El sistema mantiene renderizado fluido (basado en captura 3)
  - Los frames se renderizan de forma consistente
  - No se observan drops significativos de frames
  - Lifecycle events se manejan correctamente

- **Llamadas redundantes**:
  - ⏳ Requiere captura específica de Network tab para análisis detallado
  - Se recomienda verificar si hay llamadas duplicadas al navegar

- **Uso de caché**:
  - ✅ Room Database implementada para caché local
  - ✅ Coil implementa caché de imágenes
  - Verificar que las listas usen datos cacheados cuando sea posible

- **Recomendaciones**:
  - Capturar específicamente la pestaña Network para análisis completo
  - Implementar estrategia de refresh manual (pull-to-refresh) para reducir llamadas automáticas
  - Considerar TTL (Time To Live) para datos cacheados

---
