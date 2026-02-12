Permisos y Roles del Repositorio
Este repositorio tiene configuración de permisos para garantizar un flujo de trabajo seguro y ordenado bajo metodología DevOps.

Rol del Líder (Admin)
Configura reglas de protección de la rama main
Supervisa el cumplimiento del flujo DevOps
Puede aprobar y realizar merge de Pull Requests
Gestiona colaboradores y permisos

Rol del Revisor Técnico (Maintain)
Revisa Pull Requests
Solicita cambios si es necesario
Aprueba cambios cuando cumplen estándares
Puede realizar merge después de aprobación

Rol de los Desarrolladores (Write)
Crean ramas personales
Trabajan en funcionalidades o corrección de errores
Realizan commits claros y descriptivos
Suben cambios mediante Pull Request
No pueden hacer push directo a main

🔒 Protección de la Rama main
La rama main cuenta con las siguientes reglas activas:
❌ No se permite push directo
✅ Se requiere Pull Request para realizar cambios
✅ Se requiere al menos 1 aprobación antes del merge
✅ Se deben resolver conflictos antes de integrar

Esto garantiza:
Integridad del código
Trabajo colaborativo ordenado
Control de calidad antes de integrar cambios

Aplicación correcta del flujo DevOps
