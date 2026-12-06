# Evidencia 2 - Procesos internos y cierre

Proyecto: Calculadora Ágil. Modalidad: desarrollo individual. Repositorio: https://github.com/DannyPhantomuwu/CalculadoraAgil-  
Jira: https://cardanus139.atlassian.net/jira/software/projects/CALC/boards/3

## Retrospectiva de la iteración anterior

**Lo que funcionó:** se organizó el backlog en Jira, se trabajó en ramas de GitHub, se utilizaron Pull Requests y se aprobaron 10 pruebas funcionales manuales en el emulador Android y 15 pruebas automáticas en el equipo del desarrollador.

**Dificultades reales:** la configuración de Flutter y NDK tomó varios intentos; la interfaz mostró un desbordamiento vertical visible en el emulador, a pesar de que la batería de pruebas automatizadas anterior había aprobado; la sincronización del estado del Sprint en Jira quedó atrasada.

**Dos acciones de mejora implementadas o iniciadas para la siguiente iteración:**
1. Agregar un pipeline automatizado (PR #11) que ejecuta instalación, análisis estático, pruebas y build de APK. La medida se considera implementada por completo solo cuando GitHub Actions pase en `main`.
2. Registrar el desbordamiento en Jira (CALC-8), relacionarlo con CALC-1 y preparar una corrección con un widget test específico para pantallas compactas (PR #12). Se considera solucionado solo tras validar de nuevo en un emulador real y adjuntar la evidencia.

## Definition of Done (DoD)

Una historia solo se cambia a **Listo** cuando:
1. Sus criterios de aceptación están descritos y verificados.
2. El código está versionado y su Pull Request se integró en la rama principal.
3. La aplicación compila para Android sin errores.
4. El análisis estático de Flutter y las pruebas automatizadas del pipeline terminan correctamente.
5. Si cambia la interfaz, se prueba en el emulador y no muestra overflow.
6. Se documentan resultados, riesgos residuales y evidencia en Jira.
7. No quedan defectos críticos abiertos asociados a la historia.

## Estado de Sprint

La herramienta seguía mostrando el Sprint 1 activo al revisar el proyecto el 6 de diciembre de 2026, pese a que su fecha planeada de término fue el 15 de noviembre. CALC-1 a CALC-4 aparecían como "En curso"; por ello no se afirma que exista cierre formal ni burndown final validado.

**Sprint Review por completar:** revisar la aceptación de CALC-1 a CALC-4 contra el DoD, cerrar o replanear historias en Jira según el resultado y registrar el burndown real. Hasta terminar eso, el Sprint no se informa como completado.

## Seguimiento de CI y bug

- Workflow: `.github/workflows/flutter-ci.yml` (PR #11)
- Validación automatizada: `flutter analyze`, `flutter test -r expanded` y `flutter build apk --debug`.
- Bug: https://cardanus139.atlassian.net/browse/CALC-8
- Corrección en revisión: https://github.com/DannyPhantomuwu/CalculadoraAgil-/pull/12
- **Pendiente de evidencia:** capturas del run exitoso de Actions y prueba de ausencia de overflow en Android.

Esta documentación resume hechos reales e indica por separado las verificaciones pendientes; no sustituye una ceremonia en vivo ni una grabación de demo.
