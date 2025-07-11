**Requerimientos Funcionales (RF)**
## Módulo de Personas (Base)
* RF-001: El sistema debe permitir registrar datos básicos de personas (ID, nombre, apellidos, dirección). (Aplica para estudiantes y docentes).

* RF-002: El sistema debe diferenciar entre roles: estudiante y docente.

## Módulo de Estudiantes
* RF-003: Registrar información específica de estudiantes:

* Matrícula (única).

## Promedio académico (numérico, valor inicial 0.0).

* RF-004: Permitir a los estudiantes autenticarse para ver su perfil académico (promedio, materias inscritas).

## Módulo de Docentes
* RF-005: Registrar información específica de docentes:

* Salario (valor positivo).

* Profesión (lista predefinida: Ingeniero, Licenciado, etc.).

## Módulo de Consultas
* RF-006: Buscar personas (estudiantes/docentes) por ID, nombre o apellido.

* RF-007: Mostrar perfiles completos con datos generales y específicos según el rol.

## Módulo de Seguridad
* RF-008: Solo usuarios autorizados (administradores) pueden crear, editar o eliminar registros.

* RF-009: Estudiantes y docentes solo pueden ver/editar su propia información.

## Requerimientos No Funcionales (RNF)
Usabilidad
* RNF-001: Interfaz intuitiva con roles diferenciados (estudiante, docente, admin).

* RNF-002: Tiempo de respuesta máximo de 2 segundos en búsquedas.

## Rendimiento
* RNF-003: Soporte para hasta 10,000 registros simultáneos sin degradación de performance.

## Seguridad
* RNF-004: Autenticación obligatoria con contraseña encriptada (SHA-256 o superior).

* RNF-005: Backup automático diario de la base de datos.

## Tecnológicos
* RNF-006: Compatibilidad con navegadores modernos (Chrome, Firefox, Edge).

* RNF-007: API RESTful para integración con otros sistemas académicos.

## Mantenibilidad
* RNF-008: Documentación técnica del código (mínimo 80% de cobertura).