# 🧪 Estrategia de Pruebas - Iteración 2

> **Proyecto**: Vinilos Mobile - Grupo 13
> **Iteración**: Sprint 2
> **Fecha**: Noviembre 2025

---

## 1. Objetivo

Validar las funcionalidades implementadas en Sprint 2 (HU03-HU05) mediante pruebas automatizadas End-to-End (E2E) y análisis de desempeño, garantizando que no se introdujeron regresiones en Sprint 1 (HU01-HU02, HU06).

---

## 2. Alcance

**Historias de Usuario Sprint 2**:
- HU03: Consultar listado de artistas
- HU04: Consultar detalle de artista
- HU05: Consultar listado de coleccionistas

**Pruebas de regresión Sprint 1**:
- HU01: Consultar catálogo de álbumes
- HU02: Consultar detalle de un álbum
- HU06: Consultar detalle de coleccionista

**Fuera de alcance**: HU07 y HU08 (Sprint 3), pruebas de seguridad.

---

## 3. Tipos de Pruebas

### 3.1 Pruebas E2E Automatizadas
- **Herramienta**: Espresso + Compose Testing
- **Objetivo**: Validar flujos completos de usuario (navegación, carga de datos, integración API)

### 3.2 Pruebas de Desempeño
- **Herramienta**: Android Profiler
- **Objetivo**: Medir y optimizar CPU, memoria y red
- **Métricas clave**:
  - Tiempo de carga de pantallas (< 2s)
  - Consumo de memoria (< 100 MB)
  - Tiempo de respuesta API (< 1s)
  - Ausencia de ANRs (Application Not Responding)

---

## 4. Herramientas

| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| Espresso | 3.7.0 | Framework de pruebas UI |
| JUnit | 4.13.2 | Framework de pruebas |
| AndroidX Test | 1.3.0 | Librerías de testing |
| Android Profiler | - | Análisis de rendimiento (CPU, Memory, Network) |

---

## 5. Inventario de Pruebas

### Matriz de Trazabilidad

| HU | Descripción | Casos E2E |
|----|-------------|-----------|
| HU01 | Consultar catálogo de álbumes | 3 |
| HU02 | Consultar detalle de álbum | 3 |
| HU03 | Consultar listado de artistas | 2 |
| HU04 | Consultar detalle de artista | 3 |
| HU05 | Consultar listado de coleccionistas | 2 |
| HU06 | Consultar detalle de coleccionista | 3 |
| Contexto | Validación de contexto | 1 |
| **TOTAL** | | **17** |

---

## 6. Análisis de Desempeño

### 6.1 Métricas de Rendimiento

| Métrica | Objetivo | Herramienta |
|---------|----------|-------------|
| Tiempo de inicio de app | < 3s | Android Profiler (CPU) |
| Tiempo de carga de pantallas | < 2s | Android Profiler (CPU) |
| Consumo de memoria en reposo | < 80 MB | Android Profiler (Memory) |
| Consumo de memoria en uso | < 120 MB | Android Profiler (Memory) |
| Tiempo de respuesta API | < 1s | Android Profiler (Network) |
| Frames por segundo (FPS) | ≥ 60 fps | GPU Profiling |

### 6.2 Escenarios de Prueba de Desempeño

1. **Carga inicial de la app**
   - Medir tiempo desde launch hasta pantalla Home
   - Validar ausencia de ANRs

2. **Navegación entre pantallas**
   - Medir tiempo de transición entre pantallas
   - Validar fluidez de animaciones (60 fps)

3. **Operaciones de red**
   - Medir tiempo de carga de listas (álbumes, artistas, coleccionistas)
   - Validar uso de caché para reducir llamadas API

4. **Navegación a detalles**
   - Medir tiempo de carga de detalle de álbum/artista/coleccionista
   - Validar consumo de memoria durante la operación

### 6.3 Criterios de Aceptación de Desempeño

- ✅ Todas las pantallas cargan en < 2 segundos
- ✅ No hay ANRs durante el uso normal
- ✅ Consumo de memoria < 120 MB en uso activo
- ✅ Todas las llamadas API responden en < 1 segundo
- ✅ App mantiene 60 fps durante navegación

---

## 7. Ejecución de Pruebas

### 7.1 Pruebas E2E

**Comando**:
```bash
cd android-app
./gradlew connectedAndroidTest
```

**Requisitos**: Emulador Android API 21+ y conexión a internet.

### 7.2 Pruebas de Desempeño

**Pasos**:
1. Abrir Android Studio
2. Ejecutar app en emulador/dispositivo
3. Abrir **View > Tool Windows > Profiler**
4. Iniciar sesión de profiling
5. Ejecutar escenarios de prueba
6. Capturar screenshots de métricas
7. Exportar datos para análisis

---

## 8. Gestión de Defectos

Los defectos encontrados se reportarán como issues en GitHub con:
- **Etiquetas**: `bug`, `iteration-2`, `performance` (si aplica)
- **Información requerida**:
  - HU afectada
  - Caso de prueba que falló
  - Pasos para reproducir
  - Resultado esperado vs. actual
  - Screenshots/logs (si aplica)

---

## 9. Criterios de Éxito

### Pruebas Funcionales
- ✅ 17 casos de prueba E2E ejecutados exitosamente
- ✅ 100% de pruebas sin errores críticos
- ✅ 0 regresiones detectadas en Sprint 1

### Pruebas de Desempeño
- ✅ Todas las métricas cumplen objetivos
- ✅ Reporte de perfilamiento documentado
- ✅ No hay ANRs ni memory leaks

---

**Equipo Grupo 13 - Noviembre 2025**

