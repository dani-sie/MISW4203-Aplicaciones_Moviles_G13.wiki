# Acta de Reunión - Semana 5 (Grupo 13)

**Fecha:** 2025-11-03  
**Hora:** 18:00 - 19:00 (GMT-5)  
**Lugar:** Google Meet

---

## Asistentes

| Nombre         | Correo                     | GitHub                                           |
|----------------|----------------------------|--------------------------------------------------|
| Cristian Rubio | c.rubioa@uniandes.edu.co   | [@cristianrubioa](https://github.com/cristianrubioa) |
| David Cruz     | df.cruza@uniandes.edu.co   | [@dfcruza](https://github.com/dfcruza)               |
| Santiago Mora  | s.moraf@uniandes.edu.co    | [@sanmofe](https://github.com/sanmofe)               |
| Daniel Sierra  | dani-sie@uniandes.edu.co   | [@dani-sie](https://github.com/dani-sie)             |

---

## Orden del día

1. Revisión de objetivos para la primera semana de la iteración 2  
2. Actualización de documentación en la Wiki  
3. Verificación de acceso y configuración del repositorio  
4. Planificación de tareas para HU07 y HU08  
5. Revisión del tablero de issues y asignaciones

---

## Objetivos de la Semana 5 (Iteración 2)

### Acceso y Repositorio
- Verificar que **el equipo Uniandes** accede al repositorio (código, releases y Wiki).
- Mantener **GitFlow**:
  - `main`: base estable con `v1.0.0`.
  - `develop`: rama activa de iteración 2.
  - Features: `feature/HU07-crear-album`, `feature/HU08-asociar-tracks`.

### Documentación en la Wiki
- Agregar **gráfica de velocidad** del Sprint 1 y **reflexión** de estimación.
- Actualizar **estrategia de pruebas** de la iteración 2.
- Publicar **diseño arquitectónico** extendido (clases, componentes y flujos de HU07/HU08).

### Configuración del Repositorio
- Publicar **APK del release `v2.0.0`** en GitHub Releases.
- Etiquetar la versión como **release oficial `v2.0.0`**.
- Iniciar commits de avance de iteración 2 en `develop` mediante PRs con **Squash and Merge**.

### Tablero del Proyecto
- Registrar **issues de las 3 iteraciones** y asignarlos.
- Alinear estados (To Do / In Progress / In Review / Done) con responsables.
- Trazabilidad de PRs vinculados a issues.

---

## Distribución de Trabajo - Semana 5

### Cristian Rubio
- Configurar y auditar **GitFlow**; revisar PRs iniciales.
- Iniciar **HU07 (Crear álbum)**: ViewModel + Repository + casos de uso.
- Actualizar **diseño arquitectónico** en Wiki.

### Santiago Mora
- Desarrollar **HU08 (Asociar tracks)**: UI Compose + Service Adapter.
- Verificar consumo de **API REST** y manejo de errores.
- Crear/actualizar issues y asignaciones.

### Daniel Sierra
- Actualizar **estrategia de pruebas** en Wiki (E2E HU07/HU08).
- Preparar pruebas automatizadas (Espresso/Kraken) iniciales.
- Validar cobertura mínima y criterios de aceptación.

### David Cruz
- Diseñar pantallas y **componentes reutilizables** (Compose) para HU07/HU08.
- Asegurar consistencia visual con guía de estilos.
- Prototipos y handoff en el repositorio/Wiki.

---

## Decisiones Tomadas

1. **GitFlow obligatorio** con PRs usando **Squash and Merge**.  
2. **`v2.0.0`** será el **release** base de la iteración 2 (APK en Releases).  
3. Priorizar **HU07** y **HU08** en esta semana.  
4. Publicar **velocidad y reflexión del Sprint 1** en Wiki antes del **2025-11-07**.  
5. Incluir **micro-optimizaciones** (red/caché) como tareas técnicas paralelas.

---

## Acuerdos

1. Cada miembro realizará **≥1 contribución en `develop`** antes del viernes.  
2. El tablero reflejará **estado actualizado** y responsables por issue.  
3. Revisión de **Wiki completa** en la siguiente reunión (documentación esperada).  
4. Integrar **pruebas E2E iniciales** para HU07 al cierre de la semana.

---

## Próximos pasos

- [ ] Actualizar Wiki con:
  - Gráfica de velocidad Sprint 1  
  - Reflexión de estimación  
  - Estrategia de pruebas (iteración 2)  
  - Diseño arquitectónico extendido  
- [ ] Crear y asignar issues del Sprint 2  
- [ ] Avanzar desarrollo de HU07 y HU08  
- [ ] Integrar commits bajo GitFlow (PRs con Squash and Merge)  
- [ ] Documentar **micro-optimizaciones** y primeros resultados de pruebas

---

## Observaciones

- Trabajo colaborativo y distribución clara de responsabilidades.  
- Reforzar calidad de código y documentación.  
- **Revisión intermedia:** sábado **2025-11-08** para validar avances.

---

**Próxima reunión:** Lunes **2025-11-10**, 18:00 (Sprint Review - Semana 6)
