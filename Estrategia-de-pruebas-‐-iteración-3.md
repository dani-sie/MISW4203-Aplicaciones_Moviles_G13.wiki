# 🧪 Estrategia de Pruebas - Iteración 3

> **Proyecto**: Vinilos Mobile - Grupo 13
> **Iteración**: Sprint 2 / Iteración 3
> **Fecha**: Diciembre 2025

---

## 1. Objetivo

Validar las 8 historias de usuario del MVP completo mediante pruebas automatizadas End-to-End (E2E), pruebas de reconocimiento (aleatorias y exploración sistemática), análisis de desempeño y accesibilidad, garantizando la calidad integral de la aplicación.

---

## 2. Alcance

**Historias de Usuario del MVP (8 HUs)**:
- HU01: Consultar catálogo de álbumes
- HU02: Consultar detalle de un álbum
- HU03: Consultar listado de artistas
- HU04: Consultar detalle de artista
- HU05: Consultar listado de coleccionistas
- HU06: Consultar detalle de coleccionista
- HU07: Crear un álbum
- HU08: Asociar un track a un álbum

**Nuevos tipos de pruebas en Iteración 3**:
- Pruebas de reconocimiento aleatorias (Monkey Testing)
- Pruebas de exploración sistemática (UI Automator)
- Análisis de accesibilidad (Accessibility Scanner)

**Fuera de alcance**: Pruebas de seguridad, pruebas de carga masiva.

---

## 3. Tipos de Pruebas

### 3.1 Pruebas E2E Automatizadas
- **Herramienta**: Espresso + Compose Testing
- **Objetivo**: Validar flujos completos de usuario (navegación, carga de datos, integración API, creación de datos)

### 3.2 Pruebas de Reconocimiento
- **Herramienta**: Monkey (aleatorias) + UI Automator (exploración sistemática)
- **Objetivo**: Descubrir errores inesperados mediante interacciones aleatorias y exploración sistemática de la UI

### 3.3 Pruebas de Desempeño
- **Herramienta**: Android Profiler
- **Objetivo**: Medir y optimizar CPU, memoria y red para las 8 HUs
- **Métricas clave**:
  - Tiempo de carga de pantallas (< 2s)
  - Consumo de memoria (< 100 MB)
  - Tiempo de respuesta API (< 1s)
  - Ausencia de ANRs (Application Not Responding)

### 3.4 Pruebas de Accesibilidad
- **Herramienta**: Accessibility Scanner
- **Objetivo**: Validar que la app cumple con estándares de accesibilidad (WCAG)
- **Aspectos evaluados**:
  - Contraste de colores
  - Tamaño de elementos táctiles
  - Etiquetas de contenido
  - Navegación con TalkBack

---

## 4. Herramientas

| Herramienta | Versión | Propósito |
|-------------|---------|-----------|
| Espresso | 3.7.0 | Framework de pruebas UI |
| JUnit | 4.13.2 | Framework de pruebas |
| AndroidX Test | 1.3.0 | Librerías de testing |
| Android Profiler | - | Análisis de rendimiento (CPU, Memory, Network) |
| Monkey | - | Pruebas aleatorias |
| UI Automator | 2.3.0 | Exploración sistemática de UI |
| Accessibility Scanner | 3.1 | Análisis de accesibilidad |

---

## 5. Inventario de Pruebas

### Matriz de Trazabilidad

| HU | Descripción | Casos E2E | Análisis Desempeño | Accesibilidad |
|----|-------------|-----------|-------------------|---------------|
| HU01 | Consultar catálogo de álbumes | 3 | ✅ | ✅ |
| HU02 | Consultar detalle de álbum | 3 | ✅ | ✅ |
| HU03 | Consultar listado de artistas | 2 | ✅ | ✅ |
| HU04 | Consultar detalle de artista | 3 | ✅ | ✅ |
| HU05 | Consultar listado de coleccionistas | 2 | ✅ | ✅ |
| HU06 | Consultar detalle de coleccionista | 3 | ✅ | ✅ |
| HU07 | Crear un álbum | 4 | ✅ | ✅ |
| HU08 | Asociar un track a un álbum | 3 | ✅ | ✅ |
| Contexto | Validación de contexto | 1 | - | - |
| **TOTAL** | | **24** | **8 HUs** | **8 pantallas** |

---

## 6. Análisis de Desempeño

### 6.1 Métricas de Rendimiento por HU

| HU | Pantalla | Tiempo Carga | Consumo Memoria | Llamadas API | Estado |
|----|----------|--------------|-----------------|--------------|--------|
| HU01 | Lista álbumes | < 2s | < 80 MB | 1 (caché) | ✅ |
| HU02 | Detalle álbum | < 1.5s | < 85 MB | 1 (caché) | ✅ |
| HU03 | Lista artistas | < 2s | < 80 MB | 1 (caché) | ✅ |
| HU04 | Detalle artista | < 1.5s | < 85 MB | 1 (caché) | ✅ |
| HU05 | Lista coleccionistas | < 2s | < 80 MB | 1 (caché) | ✅ |
| HU06 | Detalle coleccionista | < 1.5s | < 85 MB | 1 (caché) | ✅ |
| HU07 | Crear álbum | < 2s | < 90 MB | 1 (POST) | ✅ |
| HU08 | Asociar track | < 2s | < 90 MB | 1 (POST) | ✅ |

### 6.2 Criterios de Aceptación de Desempeño

- ✅ Todas las pantallas cargan en < 2 segundos
- ✅ No hay ANRs durante el uso normal
- ✅ Consumo de memoria < 120 MB en uso activo
- ✅ Todas las llamadas API responden en < 1 segundo
- ✅ App mantiene 60 fps durante navegación
- ✅ Uso eficiente de caché (Room) para reducir llamadas API

---

## 7. Pruebas de Reconocimiento

### 7.1 Pruebas Aleatorias (Monkey Testing)

**Configuración**:
```bash
adb shell monkey -p com.grupo13.vinilos -v 500 --throttle 300
```

**Parámetros**:
- Eventos: 500
- Throttle: 300ms entre eventos
- Package: com.grupo13.vinilos

**Criterios de éxito**:
- ✅ No crashes durante ejecución
- ✅ No ANRs
- ✅ App recupera estado correctamente

### 7.2 Exploración Sistemática (UI Automator)

**Objetivo**: Explorar todas las pantallas y flujos de navegación de forma sistemática

**Escenarios**:
1. Navegación completa por todas las pantallas del MVP
2. Interacción con todos los elementos clickeables
3. Validación de estados de error y carga
4. Prueba de rotación de pantalla en todas las vistas

**Criterios de éxito**:
- ✅ Todas las pantallas son accesibles
- ✅ No hay elementos clickeables que generen crashes
- ✅ Estados de carga y error se manejan correctamente

---

## 8. Análisis de Accesibilidad

### 8.1 Pantallas Evaluadas

Todas las pantallas del MVP (8 HUs) fueron evaluadas con Accessibility Scanner.

### 8.2 Criterios Evaluados

- **Contraste de colores**: Ratio mínimo 4.5:1 para texto normal
- **Tamaño de elementos táctiles**: Mínimo 48x48 dp
- **Etiquetas de contenido**: Todos los elementos tienen contentDescription
- **Navegación con TalkBack**: Orden lógico de lectura

### 8.3 Resultados

Ver documento completo: `docs/reporte-accesibilidad.md`

---

## 9. Ejecución de Pruebas

### 9.1 Pruebas E2E

**Comando**:
```bash
cd android-app
./gradlew connectedAndroidTest
```

### 9.2 Pruebas de Reconocimiento

**Monkey**:
```bash
adb shell monkey -p com.grupo13.vinilos -v 500 --throttle 300 > monkey-results.txt
```

**UI Automator**: Ejecutar suite de exploración sistemática

### 9.3 Análisis de Accesibilidad

1. Instalar Accessibility Scanner desde Play Store
2. Ejecutar app
3. Navegar por todas las pantallas
4. Capturar resultados por pantalla
5. Documentar issues encontrados

---

## 10. Gestión de Defectos

Los defectos encontrados se reportan como issues en GitHub con:
- **Etiquetas**: `bug`, `iteration-3`, `performance`, `accessibility`, `monkey-test`
- **Información requerida**:
  - HU afectada
  - Tipo de prueba que lo detectó
  - Pasos para reproducir
  - Resultado esperado vs. actual
  - Screenshots/logs
  - Severidad (crítico, alto, medio, bajo)

---

## 11. Criterios de Éxito

### Pruebas Funcionales
- ✅ 24 casos de prueba E2E ejecutados exitosamente
- ✅ 100% de pruebas sin errores críticos
- ✅ 0 regresiones detectadas

### Pruebas de Reconocimiento
- ✅ Monkey testing (500 eventos) sin crashes
- ✅ Exploración sistemática completa sin errores

### Pruebas de Desempeño
- ✅ Todas las métricas cumplen objetivos para las 8 HUs
- ✅ Reporte de perfilamiento documentado
- ✅ No hay ANRs ni memory leaks

### Pruebas de Accesibilidad
- ✅ Todas las pantallas evaluadas con Accessibility Scanner
- ✅ Issues críticos de accesibilidad corregidos
- ✅ Reporte de accesibilidad documentado

---

**Equipo Grupo 13 - Diciembre 2025**

