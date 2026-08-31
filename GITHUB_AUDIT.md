# Auditoría de GitHub para portafolio — Víctor Guzmán

## Criterio de selección

Para contratación backend se priorizaron repositorios que demuestran:

1. solución de un problema concreto;
2. estructura y separación de responsabilidades;
3. persistencia y modelado de datos;
4. APIs / integración de sistemas;
5. pruebas, seguridad o documentación;
6. capacidad de explicar decisiones técnicas.

## Tier A — Mostrar en el portafolio

### 1. `examen-project-spring-boot-reportes` — LogiTrack IQ
**Rol en portafolio:** proyecto principal.

Señales fuertes: Spring Boot, Java 17, MySQL, JWT/roles, Swagger/OpenAPI, Docker Compose, MCP, n8n, auditoría, pruebas y documentación de arquitectura.

### 2. `MCP-postgreSQL-Antigravity` — Clínica Vitalis
**Rol en portafolio:** IA + datos + seguridad.

Señales fuertes: PostgreSQL/Supabase, integridad, prevención de doble reserva, transacciones, MCP write/read-only, pruebas de prompt injection y reflexión sobre límites de producción.

### 3. `n8n-portfolio`
**Rol en portafolio:** automatización e integración.

Señales fuertes: n8n self-hosted, Docker/WSL2, REST API, GitHub API, JavaScript, versionamiento automático y ejecución programada.

### 4. `ElectroMart`
**Rol en portafolio:** fundamentos Java y diseño orientado a objetos.

Señales fuertes: Java 17, MVC, dominio, roles, pedidos, stock, DAO/SQL, estructura de paquetes y pruebas.

### 5. `gaseosas-del-valle-bd`
**Rol en portafolio:** profundidad SQL y modelado.

Señales fuertes: ERD, MySQL, restricciones, funciones, triggers, FOR UPDATE, vistas y auditoría.

## Tier B — Mantener como soporte / historial, pero no destacar en Home

- `test_postsql` — útil como evidencia SQL/PostgreSQL, pero menos completo que Gaseosas del Valle y Vitalis.
- `Proyecto_Python_Victor_Guzman` — evidencia modular de Python; conviene limpiar `__pycache__` y documentar mejor antes de mostrarlo.
- `n8n` y `n8n_chat` — workflows útiles, pero `n8n-portfolio` los comunica mejor profesionalmente.
- `Fundacion-Patitas-Felices` — evidencia frontend/maquetación; no refuerza tanto el posicionamiento backend.
- `api-excel-importer` — tiene Express/Multer/XLSX/Jest instalados, pero la implementación visible es demasiado pequeña para portafolio hoy.
- `examen_mySQL` — puede apoyar conocimiento SQL, pero existe evidencia superior.
- `miniproyectos` — mantener como aprendizaje.
- `Proyecto_Python_VictorGuzman` y otros proyectos académicos de Python — útiles como historial, no como primera impresión.

## Tier C — No usar como señal principal de contratación

Repositorios de clase, pruebas o aprendizaje como `test`, `testc4`, `jlhk`, `clase-victor`, `clase-ramas`, `classRama`, `practica-git`, `skill-markdown`, `taller`, `taller-2`, `taller-classroom`, `campusland`, `campus-python`, `clasecreacionrepositorio`, `repositorio-henry`, `Curso.Prep.Henry`, `javascrip`, `funcion-dados-js`, etc.

No es necesario borrarlos: pueden conservarse como historial. Para mejorar la primera impresión, conviene **archivar o volver privados** los que no tengan valor público, especialmente los vacíos, duplicados o de prueba.

## Próxima mejora recomendada del perfil GitHub

1. Crear repositorio de perfil `vaguzmang/vaguzmang` con README profesional.
2. Fijar (pin) 6 repositorios: LogiTrack IQ, Clínica Vitalis, n8n Portfolio, ElectroMart, Gaseosas del Valle y el propio portafolio web.
3. Normalizar nombres/descripciones/topics de los proyectos destacados.
4. Mejorar README de ElectroMart y documentar persistencia actual.
5. Limpiar archivos generados (`__pycache__`, `.pyc`) en proyectos Python.
6. Archivar o privatizar repositorios de clase/prueba que compitan con la señal profesional.
7. Agregar capturas/diagramas a cada repositorio destacado.
8. Incorporar GitHub Actions en al menos LogiTrack para build/tests automáticos.
