# Rumbo-PUC

Portal académico, calculadora de notas (escala chilena `1.0` a `7.0`), predictor de Examen Final y calendario interactivo para estudiantes de la **Pontificia Universidad Católica de Chile (PUC)**.

## Funcionalidades principales
- **Calculadora y predictor PUC (`1.0` – `7.0`):**
  - Interrogaciones (**I1, I2, I3**), **Solemnes** y **Controles / Tareas** ponderados al 100% de la Nota de Presentación, con selector de tipo de evaluación.
  - Ponderación configurable por ramo de **% Presentación / % Examen Final** (por defecto `70% / 30%`).
  - **Nota de Eximición** configurable por ramo (por defecto `5.0`) con opción de *Sin eximición / Examen obligatorio*.
  - Soporte de punto o coma decimal (`5.4` o `5,4`), promedio actual excluyendo evaluaciones pendientes y cálculo automático de nota necesaria en evaluaciones pendientes y Examen Final.
  - Estados claros: **Ramo en curso**, **Eximido**, **Aprobado** (`>= 4.0`) y **Reprobado** (`< 4.0`).
- **Periodos regulares y TAV:** soporte para semestres regulares (`AAAA-1`, `AAAA-2`) y **TAV** (Temporada Académica de Verano, `AAAA-TAV`) con catálogo independiente.
- **Calendario interactivo:** vista mensual, detalle diario, colores por ramo, fechas editables y eventos personales.
- **Multi-Campus UC:** San Joaquín, Casa Central, Lo Contador, Oriente y Villarrica.
- **Horarios de consulta:** directorio público filtrable por campus y ramo, administrado exclusivamente desde el panel de administrador.
- **Importador de programas (PDF/DOCX/TXT):** reconoce Interrogaciones (`I1`, `I2`, `I3`), Solemnes, Controles, Tareas, Laboratorios, Examen Final, Eximición, TAV y escala `1.0–7.0`.
- **Sincronización cifrada E2E:** respaldo en Cloud Firestore con cifrado AES-GCM-256 en el navegador y modo local sin cuenta.
- **Tema claro y oscuro:** identidad institucional clásica UC (Azul UC, Dorado y Crema) con contraste WCAG AA verificado.

## Archivos del repositorio
- `index.html`: aplicación web completa (HTML/CSS/JS).
- `firestore.rules`: reglas de seguridad de Cloud Firestore con lista multi-admin extensible.
- `firestore.indexes.json`, `firebase.json`, `.firebaserc`: configuración para despliegues con Firebase CLI.
- `SETUP_FIREBASE_PUC.md`: guía de referencia de configuración y administración en Firebase.
