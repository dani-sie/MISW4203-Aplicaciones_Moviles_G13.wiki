# Resultados de Pruebas - Iteración 3

## 📊 Resumen

| Métrica | Valor |
|---------|-------|
| **Total de Tests** | 27 |
| **✅ Exitosos** | 27 (100%) |
| **❌ Fallidos** | 0 (0%) |
| **⏱️ Tiempo** | 5m 33s |
| **📱 Dispositivo** | Android 16 (API 36) |
| **📅 Fecha** | 2025-11-28 |

```bash
➜  android-app git:(main) ✗ ./gradlew connectedAndroidTest


> Task :app:kaptGenerateStubsDebugAndroidTestKotlin
w: Kapt currently doesn't support language version 2.0+. Falling back to 1.9.

> Task :app:connectedDebugAndroidTest
Starting 27 tests on Medium_Phone_API_36.1(AVD) - 16

Medium_Phone_API_36.1(AVD) - 16 Tests 1/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 2/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 3/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 4/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 5/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 7/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 8/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 9/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 10/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 11/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 13/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 14/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 15/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 16/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 17/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 18/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 19/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 20/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 22/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 24/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 25/27 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 26/27 completed. (0 skipped) (0 failed)
Finished 27 tests on Medium_Phone_API_36.1(AVD) - 16

BUILD SUCCESSFUL in 5m 33s
74 actionable tasks: 7 executed, 67 up-to-date
➜  android-app git:(main) ✗ 
```
<img width="820" height="436" alt="Screenshot from 2025-11-28 23-58-21" src="https://github.com/user-attachments/assets/ed839f49-f0ee-465f-99a1-affcfd2c1249" />


---

## ✅ Tests Exitosos (27/27)

### Sprint 1 - Regresión (10 tests)
- ✅ HU01: Consultar catálogo de álbumes (3/3)
- ✅ HU02: Consultar detalle de álbum (3/3)
- ✅ HU06: Consultar detalle de coleccionista (3/3)
- ✅ ExampleInstrumentedTest (1/1)

### Sprint 2 - Regresión (7 tests)
- ✅ HU03: Consultar listado de artistas (2/2)
- ✅ HU04: Consultar detalle de artista (3/3)
- ✅ HU05: Consultar listado de coleccionistas (2/2)

### Sprint 3 - Nuevas funcionalidades (10 tests)
- ✅ HU07: Crear un álbum (5/5)
  - E2E-HU07-01: Navegación desde Home al formulario
  - E2E-HU07-02: Verificar campos del formulario
  - E2E-HU07-03: Validación de campos vacíos
  - E2E-HU07-04: Botón habilitado al llenar campos
  - E2E-HU07-05: Navegación de regreso a Home

- ✅ HU08: Asociar tracks con un álbum (5/5)
  - E2E-HU08-01: Navegación desde Home
  - E2E-HU08-02: Verificar dropdown de álbumes
  - E2E-HU08-03: Selección de álbum muestra tracks
  - E2E-HU08-04: Botón habilitado con campos llenos
  - E2E-HU08-05: Navegación de regreso a Home

---

## 🎯 Conclusiones

- ✅ **100% de tests pasaron exitosamente (27/27)**
- ✅ **0 regresiones detectadas en Sprints 1 y 2**
- ✅ **Sprint 3 completamente funcional**
- ✅ **10 nuevos tests E2E agregados para HU07 y HU08**
- ⏱️ **Tiempo de ejecución: 5m 33s**
- 🚀 **Build exitoso**

---
