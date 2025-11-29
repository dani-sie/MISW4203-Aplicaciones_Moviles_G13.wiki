# Retrospectiva - Sprint 3

- **Fecha:** 28 de Diciembre 2025
- **Sprint:** (Iteración 3 - Semanas 7-8)
- **Equipo:** Grupo 13

---

## ✅ ¿Qué salió bien?

- **Enfoque en Accesibilidad:** Se implementó Accessibility Scanner desde el inicio y se documentaron buenas prácticas
- **Documentación de Optimizaciones:** Se documentaron micro-optimizaciones, buenas prácticas de memoria y ANR en tiempo real
- **Pruebas de Reconocimiento:** Se ejecutaron exitosamente pruebas aleatorias (Monkey) y de exploración sistemática (UI Automator)
- **Análisis de Desempeño Completo:** Se incluyó análisis detallado por cada una de las 8 HUs del MVP
- **Reporte de Perfilamiento:** Se actualizó con métricas de CPU, memoria y red para todas las HUs
- **Diseño Arquitectónico Completo:** Se actualizaron diagramas para las 8 HUs del MVP
- **GitFlow Consistente:** Uso adecuado de ramas y PRs durante todo el sprint

---

## ⚠️ ¿Qué se puede mejorar?

- **Tiempo de Ejecución de Pruebas:** Las pruebas de reconocimiento tomaron más tiempo del estimado
- **Correcciones de Accesibilidad:** Algunos issues de accesibilidad requirieron refactorización de UI
- **Coordinación de Perfilamiento:** El perfilamiento de las 8 HUs requirió mejor planificación de tiempo
- **Documentación de Issues:** Algunos errores encontrados se documentaron tarde como issues en GitHub

---

## 🎯 Acciones de mejora para futuros sprints

1. **Estimar mejor el tiempo** para pruebas de reconocimiento y perfilamiento completo
2. **Considerar accesibilidad en diseño inicial** para evitar refactorizaciones posteriores
3. **Crear issues inmediatamente** al encontrar errores durante pruebas
4. **Automatizar más el perfilamiento** para reducir tiempo manual
5. **Mantener documentación continua** que funcionó bien en este sprint

---

## 📊 Métricas

- **HUs del MVP completadas:** 8/8 (100%)
- **Pruebas E2E exitosas:** 100% (Iteraciones 1-3)
- **Issues de accesibilidad encontrados:** Documentados y corregidos
- **Cobertura de documentación:** 100%
- **Pruebas de reconocimiento:** Monkey (500 eventos) + UI Automator (exploración completa)
- **Duración:** 2 semanas

---

## 💡 Lecciones aprendidas

- La accesibilidad impacta significativamente el diseño de UI y debe considerarse desde el inicio
- Las pruebas de reconocimiento revelan casos extremos que las pruebas E2E no cubren
- El perfilamiento de múltiples HUs requiere tiempo dedicado y no puede dejarse para el final
- Documentar optimizaciones mientras se implementan ahorra tiempo y mejora la calidad
- La estrategia de pruebas completa (E2E + reconocimiento + accesibilidad + perfilamiento) da confianza en la calidad del producto

---

## 📊 Análisis Visual

### Fortalezas vs Áreas de Mejora

```mermaid
graph LR
    A["✅ FORTALEZAS"] --> B["Calificación 100/100"]
    A --> C["Documentación Completa"]
    A --> D["Pruebas E2E 100%"]
    A --> E["Perfilamiento"]
    A --> F["GitFlow Consistente"]

    G["⚠️ ÁREAS DE MEJORA"] --> H["Accesibilidad"]
    G --> I["Pruebas de Reconocimiento"]
    G --> J["Documentación Continua"]
    G --> K["Análisis de Desempeño"]

    style A fill:#4CAF50,color:#fff
    style G fill:#FF9800,color:#fff
    style B fill:#81C784,color:#fff
    style C fill:#81C784,color:#fff
    style D fill:#81C784,color:#fff
    style E fill:#81C784,color:#fff
    style F fill:#81C784,color:#fff
    style H fill:#FFB74D,color:#fff
    style I fill:#FFB74D,color:#fff
    style J fill:#FFB74D,color:#fff
    style K fill:#FFB74D,color:#fff
```
