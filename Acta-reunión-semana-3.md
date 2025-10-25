# Acta de Reunión - Semana 3 (Grupo 13)

**Fecha:** 2025-10-20  
**Hora:** 18:00 - 19:15 (GMT-5)  
**Lugar:** Google Meet

---

## Asistentes

| Nombre | Correo | GitHub |
|--------|--------|--------|
| Cristian Rubio | c.rubioa@uniandes.edu.co | [@cristianrubioa](https://github.com/cristianrubioa) |
| David Cruz | df.cruza@uniandes.edu.co | [@dfcruza](https://github.com/dfcruza) |
| Santiago Mora | s.moraf@uniandes.edu.co | [@sanmofe](https://github.com/sanmofe) |
| Daniel Sierra | dani-sie@uniandes.edu.co | [@dani-sie](https://github.com/dani-sie) |

---

## Orden del día

1. Revisión del progreso de Sprint 1 (HU01-HU06)
2. Distribución de tareas pendientes
3. Definición de estrategia de pruebas
4. Acuerdos sobre arquitectura y patrones

---

## Decisiones tomadas

### 1. Arquitectura y Patrones
- **Arquitectura MVVM** confirmada como patrón principal
- **Repository Pattern** para abstracción de datos (API + Room)
- **Dagger 2** para inyección de dependencias
- **Jetpack Compose** para UI declarativa

### 2. Estrategia de Pruebas
- Implementar pruebas E2E con **Espresso**
- Cobertura mínima: 1 prueba por cada HU
- Documentar estrategia en Wiki

### 3. Distribución de Tareas

#### HU01-HU02: Álbumes
- **Responsable principal:** Cristian Rubio
- **Apoyo:** David Cruz (UI/UX)
- **Tareas:**
  - Implementación de ViewModels y Repositories
  - Pantallas de lista y detalle
  - Integración con API
  - Pruebas E2E

#### HU03-HU04: Artistas
- **Responsable principal:** Santiago Mora
- **Apoyo:** Cristian Rubio (arquitectura)
- **Tareas:**
  - Implementación de ViewModels y Repositories
  - Pantallas de lista y detalle
  - Pruebas E2E

#### HU05-HU06: Coleccionistas
- **Responsable principal:** Daniel Sierra
- **Apoyo:** David Cruz (UI)
- **Tareas:**
  - Implementación de ViewModels y Repositories
  - Pantallas de lista y detalle
  - Pruebas E2E

#### Infraestructura y Configuración
- **Responsable principal:** Cristian Rubio
- **Tareas:**
  - Configuración de Dagger 2
  - Setup de Room Database
  - Configuración de Retrofit
  - Estructura de navegación
  - Diagramas arquitectónicos

#### Documentación
- **Responsable:** Daniel Sierra
- **Apoyo:** Todos
- **Tareas:**
  - Estrategia de pruebas
  - README con instrucciones
  - Wiki actualizada

---

## Acuerdos

1. **Deadline:** Domingo 27 de octubre, 23:59
2. **Code Review:** Mínimo 1 aprobación antes de merge
3. **Commits:** Seguir convención `tipo: descripción`
4. **Branches:** `feature/huXX-descripcion`
5. **Reunión de seguimiento:** Miércoles 23 de octubre, 20:00

---

## Próximos pasos

1. ✅ Completar implementación de HU01-HU06
2. ✅ Implementar pruebas E2E para todas las HUs
3. ✅ Documentar estrategia de pruebas
4. ✅ Crear diagramas arquitectónicos
5. ✅ Actualizar README con instrucciones de build

---

## Observaciones

- Se acordó que Cristian Rubio liderará la configuración de infraestructura debido a su experiencia previa con Dagger y arquitectura MVVM
- Todos los miembros se comprometen a revisar PRs en menos de 24 horas
- Se priorizó calidad sobre velocidad para asegurar una base sólida

---

**Próxima reunión:** Lunes 28 de octubre, 18:00 (Revisión de Sprint 1)
