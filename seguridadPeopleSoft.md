🎯 Objetivo

Este documento explica el modelo de seguridad de PeopleSoft HRMS desde un enfoque técnico y arquitectónico, orientado a:

Entrevistas técnicas (Senior / Consultor)
Diseño de soluciones
Troubleshooting avanzado
Optimización de rendimiento
🏗️ 1. Modelo de Seguridad (Visión Arquitectónica)

La seguridad en PeopleSoft está diseñada bajo un modelo híbrido:

🔑 Principio clave

“Un usuario puede acceder a una funcionalidad, pero no necesariamente a los datos dentro de ella”

🧩 2. Componentes Fundamentales [[Info Seguridad PS]]
2.1 Usuario (OPRID)
Identidad única en el sistema
Punto de consolidación de seguridad
Relaciona:
Roles
Listas de permisos
Seguridad por filas
2.2 Roles
Abstracción funcional
Agrupan listas de permisos
Permiten escalabilidad

📌 Buen diseño:

Basados en función laboral, no en usuario
2.3 Listas de Permisos

Controlan:

🔹 Seguridad del Sistema
Acceso a páginas
Acceso a componentes
Acceso a menús
🔹 Seguridad de Datos
Acceso a filas específicas
⚠️ Diferenciación clave (pregunta típica de entrevista)
Tipo	Asignación	Uso
Row-Level (ROWSECCLASS)	Directa al usuario	Seguridad por árbol
Basada en Roles (CLASSID)	A través de roles	Acceso funcional + datos no jerárquicos
🔐 3. Seguridad de Datos (Row-Level Security)
🧠 Concepto

Controla qué registros puede ver un usuario mediante:

Departamento
Empresa
Ubicación
Job Data
🔍 Funcionamiento Interno
🔥 Insight Senior
No es un filtro frontend → es SQL dinámico
Se basa en:
Vistas de seguridad
Tablas SJT
🌳 4. Seguridad por Árbol (Department Tree Security)
🧱 Estructura
⚙️ Lógica
Herencia automática
Nodo padre ⇒ acceso a hijos
Exclusión explícita requerida
💡 Insight Senior
Altamente eficiente para estructuras organizacionales grandes
Reduce mantenimiento manual
🧠 5. Tablas SJT (Security Join Tables)
🎯 Propósito

Optimizar rendimiento evitando cálculos en tiempo real

🗄️ Tablas principales
Tabla	Función
SJT_CLASS_ALL	Permisos por lista
SJT_OPR_CLS	Relación usuario-permisos
SJT_PERSON	Seguridad por persona
SJT_DEPT	Seguridad por departamento
🧬 Arquitectura
🔥 Insight Senior (muy importante)

PeopleSoft NO evalúa seguridad en tiempo real → usa materialización en SJT

🔄 6. Procesos Críticos (Batch)
🚨 Punto clave de entrevista

“Si no ejecutas los procesos SJT, la seguridad NO cambia”

🔁 Procesos principales
Proceso	Uso
SJT_CLASS_ALL	Cambios en permisos / árboles
SJT_OPR_CLS	Cambios en usuarios / roles
SJT_PERSON / DEPT	Cambios en datos
🔄 Flujo
💣 Problema típico
Usuario no ve datos
Permiso está correcto

👉 Causa:
No se ejecutó SJT

⚙️ 7. Tipos de Seguridad de Datos
7.1 Por Árbol
Jerárquica
Escalable
7.2 Por Lista de Permisos 
Valores específicos (empresa, ubicación)
No jerárquica
🧠 Comparación
Característica	Árbol	Lista
Escalabilidad	Alta	Media
Mantenimiento	Bajo	Alto
Flexibilidad	Media	Alta
🔎 8. Auditoría y Troubleshooting
🛠️ Herramientas [[[Info Seguridad PS]]]
Consulta de Seguridad
Vistas SQL
Tablas SJT
🔍 Diagnóstico típico
💡 Preguntas típicas de entrevista
❓ ¿Por qué un usuario ve la pantalla pero no los datos?

👉 Seguridad de sistema ≠ seguridad de datos

❓ ¿Qué pasa si no ejecuto SJT?

👉 La seguridad no se refleja

❓ ¿Dónde se aplica realmente la seguridad?

👉 En SQL (vistas + SJT)

❓ ¿Qué es más eficiente: árbol o lista?

👉 Árbol (para estructuras grandes)

🚀 9. Buenas Prácticas (Nivel Senior)
🧠 10. Conclusión Técnica
🧩 Resumen Senior
Seguridad = Configuración + Procesamiento Batch
SJT = Core del rendimiento
SQL = Punto real de enforcement
Árboles = Escalabilidad organizacional
🎯 Frase clave para entrevista

“La seguridad en PeopleSoft no es dinámica, es preprocesada mediante tablas SJT y aplicada a nivel SQL mediante vistas de seguridad.”