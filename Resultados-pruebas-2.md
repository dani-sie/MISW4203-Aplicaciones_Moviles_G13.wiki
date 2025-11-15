# Resultados de Pruebas - Iteración 2 (Sprint 2)

## 📊 Resumen

| Métrica | Valor |
|---------|-------|
| **Total de Tests** | 17 |
| **✅ Exitosos** | 17 (100%) |
| **❌ Fallidos** | 0 (0%) |
| **⏱️ Tiempo** | 2m 9s |
| **📱 Dispositivo** | Android 16 (API 36) |
| **📅 Fecha** | 2025-11-15 |

```bash
➜  android-app git:(main) ✗ ./gradlew connectedAndroidTest


> Task :app:kaptGenerateStubsDebugAndroidTestKotlin
w: Kapt currently doesn't support language version 2.0+. Falling back to 1.9.

> Task :app:connectedDebugAndroidTest
Starting 17 tests on Medium_Phone_API_36.1(AVD) - 16

Medium_Phone_API_36.1(AVD) - 16 Tests 1/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 2/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 4/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 5/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 7/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 8/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 9/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 12/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 13/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 14/17 completed. (0 skipped) (0 failed)
Medium_Phone_API_36.1(AVD) - 16 Tests 16/17 completed. (0 skipped) (0 failed)
Finished 17 tests on Medium_Phone_API_36.1(AVD) - 16

BUILD SUCCESSFUL in 2m 9s
74 actionable tasks: 7 executed, 67 up-to-date
➜  android-app git:(main) ✗ 

```

[Screencast from 2025-11-15 00-00-32.webm](https://github.com/user-attachments/assets/6087b8f1-258f-4fab-bd24-f5e9ff903c58)


---

## ✅ Tests Exitosos (17/17)

### Sprint 1 - Regresión (7 tests)
- ✅ HU01: Consultar catálogo de álbumes (3/3)
- ✅ HU02: Consultar detalle de álbum (3/3)
- ✅ HU06: Consultar detalle de coleccionista (3/3) - Parcial Sprint 1
- ✅ ExampleInstrumentedTest (1/1)

### Sprint 2 - Nuevas funcionalidades (7 tests)
- ✅ HU03: Consultar listado de artistas (2/2)
- ✅ HU04: Consultar detalle de artista (3/3)
- ✅ HU05: Consultar listado de coleccionistas (2/2)

---

## 🎯 Conclusiones

- ✅ **100% de tests pasaron exitosamente (17/17)**
- ✅ **0 regresiones detectadas en Sprint 1**
- ✅ **Sprint 2 completamente funcional**
- ⏱️ **Tiempo de ejecución: 2m 9s**
- 🚀 **Build exitoso**

---

## 📋 Próximos Pasos (Sprint 3)

Las siguientes historias se implementarán en Sprint 3:
- **HU07**: Crear un álbum
- **HU08**: Asociar tracks con un álbum

---

**Fecha**: 2025-11-15
**Dispositivo**: Medium_Phone_API_36.1 (Android 16)
**Equipo**: Grupo 13

