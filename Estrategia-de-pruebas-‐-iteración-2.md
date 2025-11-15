# 🧪 Estrategia de Pruebas - Iteración 2

> **Proyecto**: Vinilos Mobile - Grupo 13
> **Iteración**: Sprint 2
> **Fecha**: Noviembre 2025

---

## 1. Objetivo

Validar las funcionalidades implementadas en la Iteración 2 mediante pruebas automatizadas End-to-End (E2E) y análisis de desempeño, garantizando el cumplimiento de los criterios de aceptación y métricas de rendimiento.

---

## 2. Alcance

**Historias de Usuario cubiertas**:
- HU07: Crear un álbum
- HU08: Asociar tracks con un álbum

**Pruebas de regresión**:
- HU01-HU06 (Iteración 1): Validar que no se introdujeron defectos

**Fuera de alcance**: Pruebas de seguridad, HUs de iteración 3.

---

## 3. Tipos de Pruebas

### 3.1 Pruebas E2E Automatizadas
- **Herramienta**: Espresso + Compose Testing
- **Objetivo**: Validar flujos completos de usuario (navegación, formularios, integración API)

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

| HU | Descripción | Casos E2E | Casos Desempeño |
|----|-------------|-----------|-----------------|
| HU07 | Crear un álbum | 5 | 2 |
| HU08 | Asociar tracks con un álbum | 5 | 2 |
| HU01-HU06 | Regresión (Iteración 1) | 16 | - |
| **TOTAL** | | **26** | **4** |

### Casos de Prueba - HU07: Crear un álbum

**Pruebas E2E**:
- E2E-HU07-01: Navegación a formulario de creación de álbum
- E2E-HU07-02: Validación de campos obligatorios (nombre, fecha, género)
- E2E-HU07-03: Creación exitosa de álbum con datos válidos
- E2E-HU07-04: Manejo de errores de API (red, servidor)
- E2E-HU07-05: Visualización del álbum creado en el catálogo

**Pruebas de Desempeño**:
- PERF-HU07-01: Tiempo de carga del formulario (< 500ms)
- PERF-HU07-02: Tiempo de respuesta POST /albums (< 1s)

### Casos de Prueba - HU08: Asociar tracks con un álbum

**Pruebas E2E**:
- E2E-HU08-01: Navegación a formulario de asociación de tracks
- E2E-HU08-02: Agregar múltiples tracks a un álbum
- E2E-HU08-03: Validación de campos de track (nombre, duración)
- E2E-HU08-04: Asociación exitosa de tracks con álbum
- E2E-HU08-05: Visualización de tracks en detalle de álbum

**Pruebas de Desempeño**:
- PERF-HU08-01: Tiempo de carga del formulario (< 500ms)
- PERF-HU08-02: Tiempo de respuesta POST /albums/{id}/tracks (< 1s)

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

4. **Creación de álbum (HU07)**
   - Medir tiempo de procesamiento del formulario
   - Validar consumo de memoria durante la operación

5. **Asociación de tracks (HU08)**
   - Medir tiempo de procesamiento de múltiples tracks
   - Validar ausencia de memory leaks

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
  - Métricas de desempeño (si aplica)

---

## 9. Reporte de Resultados

Los resultados se documentarán en la Wiki con:
- Fecha de ejecución
- Total de pruebas ejecutadas/exitosas/fallidas
- Defectos encontrados (enlaces a issues)
- **Reporte de perfilamiento** (`docs/reporte-perfilamiento.md`):
  - Screenshots de Android Profiler
  - Análisis de CPU, Memory, Network
  - Recomendaciones de optimización

---

## 10. Criterios de Éxito

### Pruebas Funcionales
- ✅ 10 casos de prueba E2E implementados para HU07 y HU08
- ✅ 16 casos de regresión (HU01-HU06) ejecutados exitosamente
- ✅ 100% de pruebas ejecutadas sin errores críticos
- ✅ App funciona sin errores en Android API 21+

### Pruebas de Desempeño
- ✅ 4 casos de desempeño ejecutados
- ✅ Todas las métricas cumplen objetivos
- ✅ Reporte de perfilamiento documentado
- ✅ No hay ANRs ni memory leaks

---

**Equipo Grupo 13 - Noviembre 2025**

