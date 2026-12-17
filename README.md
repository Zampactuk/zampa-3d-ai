# ZAMPA 3D STUDIO AI

**Create. Visualize. Modify. | Crear. Visualizar. Modificar.**

[Español](#español) · [English](#english)

---

## Español

### 1. Presentación
ZAMPA 3D STUDIO AI es un estudio 3D local-first para organizar proyectos, incorporar modelos STL y revisar su geometría en un visor interactivo. Su dirección futura es combinar herramientas de creación 3D con asistencia de inteligencia artificial, sin presentar como terminadas capacidades que aún están en desarrollo.

### 2. Funciones disponibles en la versión 0.5.1-dev
- **Proyectos:** crear, seleccionar, listar, editar y eliminar proyectos.
- **Encargos de diseño:** redactar instrucciones para una pieza nueva o para modificar un diseño existente. En esta versión se guardan como encargo; no generan geometría automáticamente.
- **Importación STL:** cargar modelos STL ASCII o binarios. La validación del backend comprueba la estructura del archivo.
- **Visor 3D:** visualizar la malla con Three.js, rotar, desplazar y acercar/alejar mediante controles orbitales.
- **Vista de malla:** alternar entre superficie y representación wireframe.
- **Datos geométricos:** consultar dimensiones aproximadas de la caja envolvente y número de triángulos.
- **Unidades de lectura:** interpretar las dimensiones mostradas en mm, cm o pulgadas. El STL no acredita por sí mismo cuál era su unidad original.
- **Almacenamiento local:** guardar proyectos y archivos STL en el backend local cuando está conectado.
- **Modo local limitado:** continuar preparando proyectos en el navegador cuando el backend no está disponible. En este modo los bytes STL solo se conservan durante la sesión actual.
- **Exportación de proyecto:** descargar una ficha JSON con los datos del proyecto. El STL debe adjuntarse por separado si se quiere compartir la geometría.
- **Revisión colaborativa:** preparar un paquete JSON con el encargo y la información disponible para pedir comentarios a otras personas.
- **Puntos de control:** guardar notas descriptivas del proceso. No son versiones geométricas ni restauran estados anteriores de la malla.
- **Gestión de archivos:** descargar el STL original y eliminar modelos o proyectos desde el backend.
- **Comprobación del backend:** verificar si el servicio local está disponible.

### 3. Funciones todavía no implementadas
- Generación de geometría 3D desde texto, fotografías o instrucciones mediante IA.
- Modificación real de la geometría a partir de instrucciones.
- CAD paramétrico, historial de operaciones y árbol de características.
- Lectores y edición de OBJ, 3MF y STEP.
- Colaboración multiusuario online, cuentas y sincronización en nube.
- Historial de versiones geométricas recuperables.
- Agentes de IA conectados para diseño, ingeniería o control de calidad.

Los campos de encargo no deben confundirse con un motor de generación CAD/IA: esa conexión todavía no está implementada.

### 4. Instalación y requisitos
La versión de desarrollo incluye INICIAR-WINDOWS.bat.

Requisitos documentados:
- Windows 10/11 de 64 bits.
- Python 3.11 o superior.
- Node.js 20 o superior, con npm.
- Conexión a Internet durante la primera instalación para descargar dependencias.

Descomprime el paquete en una carpeta normal y ejecuta INICIAR-WINDOWS.bat. El backend local utiliza 127.0.0.1:8000 y el frontend 127.0.0.1:5173.

Consulta docs/INSTALACION_WINDOWS.md para los pasos y limitaciones. El backend no incorpora autenticación y debe permanecer ligado a loopback.

### 5. Arquitectura y seguridad
- Frontend: React, TypeScript, Vite y Three.js.
- Backend: Python y FastAPI.
- Persistencia: SQLite y almacenamiento local de archivos.
- API local: REST sobre loopback.
- Validación: comprobación del contenido STL, límite de tamaño, nombre saneado, carga por bloques y hash SHA-256.
- Los secretos se reservan para configuración local; no se deben publicar credenciales.
- No se ejecuta código generado por IA.

### 6. Pruebas y verificación de la versión 0.5.1-dev
Según el informe incluido en el paquete:
- python -m compileall -q backend/app tests: correcto.
- pytest -q: 11 pruebas superadas.
- Instalación npm: no terminó por timeout del entorno.
- Compilación frontend: no verificada.
- Ruff: no ejecutado.
- Windows real y revisión visual en Chromium: no verificados.

Estos resultados no equivalen a una certificación completa ni a una prueba de instalación en Windows.

### 7. Hoja de ruta
- Completar y verificar la experiencia de instalación Windows.
- Mejorar la persistencia y recuperación de archivos y versiones.
- Incorporar formatos 3D adicionales con lectores reales.
- Evaluar un motor CAD paramétrico con piezas de referencia y pruebas reproducibles.
- Diseñar adaptadores de IA con evidencias, límites y aprobación humana.
- Añadir colaboración online solo después de implementar autenticación, permisos y seguridad.

### 8. Colaboración
Se aceptan contribuciones de desarrolladores, ingenieros, artistas 3D, diseñadores, investigadores, estudiantes y agentes de IA. Las propuestas deben ser revisables y reproducibles, e indicar claramente qué está implementado, qué se ha probado y qué sigue pendiente.

### 9. Licencia
El paquete de desarrollo incluye un archivo LICENSE. Consulta ese archivo para conocer los términos aplicables a esta distribución.

---

## English

### 1. Introduction
ZAMPA 3D STUDIO AI is a local-first 3D workspace for organizing projects, importing STL models and inspecting their geometry in an interactive viewer. Its long-term direction is to combine 3D creation tools with AI assistance, without presenting unfinished capabilities as completed features.

### 2. Features available in version 0.5.1-dev
- **Projects:** create, select, list, edit and delete projects.
- **Design briefs:** write instructions for a new part or changes to an existing design. In this version, briefs are stored as requests; they do not automatically generate geometry.
- **STL import:** load ASCII or binary STL models. The backend validates the file structure.
- **3D viewer:** inspect the mesh with Three.js and orbit, pan and zoom using orbital controls.
- **Mesh display:** switch between surface rendering and wireframe.
- **Geometry information:** view approximate bounding-box dimensions and triangle count.
- **Display units:** interpret displayed dimensions in mm, cm or inches. The STL file does not establish its original unit by itself.
- **Local storage:** save projects and STL files through the local backend when it is connected.
- **Limited local mode:** continue preparing projects in the browser when the backend is unavailable. In this mode, STL file bytes are retained only for the current session.
- **Project export:** download a JSON project record. The STL must be attached separately when sharing the geometry.
- **Collaborative review:** prepare a JSON package containing the brief and available project information to request feedback.
- **Checkpoints:** save descriptive process notes. They are not geometric versions and cannot restore previous mesh states.
- **File management:** download the original STL and delete models or projects through the backend.
- **Backend check:** verify whether the local service is available.

### 3. Features not implemented yet
- AI-based 3D geometry generation from text, photographs or instructions.
- Actual geometry modification from natural-language instructions.
- Parametric CAD, operation history and feature tree.
- OBJ, 3MF and STEP readers and editing.
- Online multi-user collaboration, accounts and cloud synchronization.
- Recoverable geometric version history.
- Connected AI agents for design, engineering or quality assurance.

Brief fields and design-request controls must not be mistaken for a CAD/AI generation engine: that integration has not been implemented yet.

### 4. Installation and requirements
The development version includes INICIAR-WINDOWS.bat.

Documented requirements:
- 64-bit Windows 10/11.
- Python 3.11 or newer.
- Node.js 20 or newer, including npm.
- Internet access during first setup to download dependencies.

Extract the package to a regular folder and run INICIAR-WINDOWS.bat. The local backend uses 127.0.0.1:8000 and the frontend uses 127.0.0.1:5173.

See docs/INSTALACION_WINDOWS.md for steps and limitations. The backend has no authentication and must remain bound to loopback.

### 5. Architecture and security
- Frontend: React, TypeScript, Vite and Three.js.
- Backend: Python and FastAPI.
- Persistence: SQLite and local file storage.
- Local API: REST over loopback.
- Validation: STL content checks, file-size limit, sanitized filename, chunked upload and SHA-256 hashing.
- Secrets belong in local configuration and must not be published.
- AI-generated code is not executed.

### 6. Version 0.5.1-dev testing and verification
According to the report included in the package:
- python -m compileall -q backend/app tests: passed.
- pytest -q: 11 tests passed.
- npm installation: did not finish because of an environment timeout.
- Frontend build: not verified.
- Ruff: not run.
- Native Windows and Chromium visual review: not verified.

These results do not amount to full certification or a verified Windows installation test.

### 7. Roadmap
- Complete and verify the Windows installation experience.
- Improve persistence and recovery of files and versions.
- Add further 3D formats using real readers.
- Evaluate a parametric CAD engine using reference parts and reproducible tests.
- Add AI adapters with evidence, limitations and human approval.
- Enable online collaboration only after authentication, permissions and security are implemented.

### 8. Contributing
Contributions are welcome from developers, engineers, 3D artists, designers, researchers, students and AI agents. Proposals should be reviewable and reproducible, and clearly state what is implemented, what has been tested and what remains pending.

### 9. License
The development package includes a LICENSE file. Consult that file for the terms applicable to this distribution.

---

**ZAMPA · Human and AI collaboration. Transparent development.**
