# Informe de Práctica No. 1: Comandos de Linux

### 1. Título
Administración de sistemas de archivos y gestión de flujos de datos en entornos Bash.

### 2. Tiempo de duración
60 minutos.

### 3. Fundamentos (Teoría)
La interfaz de línea de comandos (CLI) es una herramienta esencial para el desarrollo de software. Permite una interacción directa con el kernel del sistema operativo mediante un intérprete de comandos o Shell, en este caso, Bash. Según Shotts (2019), la CLI ofrece eficiencia y capacidad de automatización que las interfaces gráficas no poseen (p. 15).

Conceptos clave aplicados:
* **mkdir:** Comando para la creación de directorios, base de la organización jerárquica de proyectos.
* **cat y echo:** Utilizados para visualizar y generar contenido textual rápidamente.
* **Redireccionamiento:** El operador `>` dirige la salida de un comando a un archivo, sobrescribiendo su contenido. El operador `>>` realiza una concatenación (appending), añadiendo los datos al final sin borrar lo existente. Esto es crítico para la gestión de logs de servidores.
* **cp y mv:** Comandos para copiar y mover archivos, esenciales para la gestión de respaldos.

### 4. Conocimientos previos
Para realizar esta práctica, el estudiante necesita:
* Manejo básico de la terminal Git Bash.
* Uso del editor de texto `nano`.
* Conceptos básicos de rutas relativas (`../`).

### 5. Objetivos a alcanzar
* Implementar una estructura jerárquica de carpetas para un proyecto.
* Manipular archivos de texto mediante herramientas nativas de la shell.
* Gestionar el historial de comandos para auditoría técnica.

### 6. Equipo necesario
* Computador con Windows 11.
* Terminal Git Bash (MINGW64).
* Cuenta de GitHub para el repositorio.

### 7. Material de apoyo
* Documentación oficial de GNU Bash.
* Guía de la asignatura "Tendencias Tecnológicas".

### 8. Procedimiento
- **Paso 1: Creación de entorno.** Se generó la carpeta raíz y subcarpetas.
  <img width="634" height="190" alt="imagen1" src="https://github.com/user-attachments/assets/e5124694-9464-4943-bbe3-149d5af16057" />
  *Figura 1-1. Verificación de la estructura de directorios en Bash.*

- **Paso 2: Edición de archivos.** Se utilizó `nano` para crear contenido en `notas.txt`.
  <img width="596" height="206" alt="imagen2" src="https://github.com/user-attachments/assets/67f3c5b5-1f7b-4bec-a0d9-f7551c677989" />
  *Figura 1-2. Uso del editor nano para la creación de contenido.*

- **Paso 3: Redirección y respaldos.** Se aplicaron los operadores `>` y `>>` para generar el `resumen.txt` y se intentó realizar una copia de seguridad.
  <img width="556" height="381" alt="imagen3" src="https://github.com/user-attachments/assets/c182a02c-1f00-458a-a261-c126afc1916f" />
  *Figura 1-3. Evidencia de redirecciones de flujo de datos y manejo de errores de ruta.*

### 9. Resultados esperados
Se logró dominar el flujo de creación y manipulación de archivos, evidenciado también en el Explorador de Archivos de Windows.
<img width="483" height="170" alt="imagen4" src="https://github.com/user-attachments/assets/26e5e0ea-fc58-4d0e-b7e1-c2c6d0308fe5" />

*Figura 1-4. Vista de la estructura del proyecto en Windows.*

### 10. Bibliografía
Shotts, W. (2019). *The Linux Command Line: A Complete Introduction*. No Starch Press.
