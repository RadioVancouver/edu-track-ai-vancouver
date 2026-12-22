# EDU TRACK AI · Colegio Vancouver

Aplicación React + Vite para organizar la elaboración de la Ficha de Trayectoria Educativa (Anexo 3) en Inicial, Primaria y Secundaria.

## Ejecutar
1. Instala Node.js 20 o superior.
2. Abre esta carpeta en Visual Studio Code.
3. En la terminal ejecuta `npm install` y luego `npm run dev`.
4. Abre la URL local indicada por Vite.

## Funcionalidad incluida en esta versión
- Panel institucional y directorio de estudiantes.
- Registro manual de estudiantes.
- Perfiles de demostración para administrador, tutor y docente de área (selector superior).
- Editor de los ocho apartados de la ficha individual.
- Registro de competencias y nivel de logro final por área.
- Importación de Excel/CSV con vista previa, detección básica de duplicados y confirmación manual.
- Generación de documento Word editable con los ocho apartados.
- Banco pedagógico local de ejemplo, sin API de IA.
- Persistencia local en el navegador para pruebas.
- Esquema SQL inicial para Supabase.

## Límites que deben conocerse
- Los perfiles visibles son un simulador; no son autenticación ni control de acceso seguro.
- El almacenamiento local solo funciona en ese navegador y equipo. No es multiusuario ni respaldo institucional.
- El importador automático de esta versión admite Excel/CSV; no interpreta directamente las libretas PDF. La extracción de los PDF Vancouver debe realizarse como proceso de importación con validación por registro.
- El Word generado es un modelo editable estructurado en ocho apartados; aún debe ajustarse visualmente a la plantilla oficial exacta y validarse con la versión normativa vigente.
- La exportación PDF puede realizarse desde el navegador con Imprimir > Guardar como PDF. La generación PDF directa y la presencia en tiempo real requieren la siguiente integración.
- No cargues datos personales de estudiantes en este prototipo local hasta completar autenticación, políticas RLS, copias de seguridad y validación institucional.

## Conectar Supabase
1. Crea un proyecto Supabase para Colegio Vancouver.
2. Copia `.env.example` a `.env` y coloca `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`.
3. Ejecuta `supabase/schema.sql` en el SQL Editor.
4. Antes de usar datos reales, implementar políticas RLS por rol y activar Supabase Auth. No usar la service_role key en el frontend.

## Esquema esperado para Excel/CSV
Encabezados mínimos: `Estudiante`, `Nivel`, `Grado`, `Seccion`. Se pueden agregar columnas extra; la versión actual conserva la fila original como referencia, pero no interpreta todavía las columnas de competencias ni asistencia.
