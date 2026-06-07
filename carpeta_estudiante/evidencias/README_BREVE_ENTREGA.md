# README breve de entrega - AgroData Integridad Pro

## 1. Nombre del estudiante

Juan David Rodríguez García

## 2. Descripción del artefacto

AgroData Integridad Pro es una aplicación web que permite analizar archivos CSV y JSON relacionados con producción rural. El sistema identifica problemas de integridad en los datos, muestra estadísticas mediante tablas y gráficos, genera alertas sobre registros incorrectos y permite exportar reportes para facilitar el análisis de la información.

## 3. Tecnologías y librerías utilizadas

| Tecnología o librería | Función                                            |
| --------------------- | -------------------------------------------------- |
| HTML                  | Estructura de la interfaz web.                     |
| CSS                   | Diseño y presentación visual de la aplicación.     |
| JavaScript            | Lógica de funcionamiento y procesamiento de datos. |
| PapaParse             | Lectura y procesamiento de archivos CSV.           |
| Chart.js              | Generación de gráficos estadísticos.               |
| SweetAlert2           | Visualización de mensajes y alertas.               |
| Font Awesome          | Uso de iconos en la interfaz.                      |
| jsPDF                 | Generación y exportación de reportes en PDF.       |

## 4. Cómo ejecutar el proyecto

Comandos utilizados:

```bash
npm install
npm run setup:libs
npm run check
npm run start
```

## 5. Errores encontrados

| Error                              | Archivo                   | Solución aplicada                                                 |
| ---------------------------------- | ------------------------- | ----------------------------------------------------------------- |
| Cantidades negativas sin validar   | js/validators.js          | Se agregó validación para detectar valores negativos.             |
| Registros duplicados no detectados | js/validators.js          | Se implementó una verificación de registros repetidos.            |
| Exportación PDF incompleta         | js/reports.js             | Se mejoró la generación del reporte PDF.                          |
| Datos inconsistentes               | data/produccion_base.csv  | Se corrigieron registros con información inválida.                |
| Campos incorrectos                 | data/inventario_base.json | Se ajustaron datos para mantener la integridad de la información. |

## 6. Conclusión

Durante esta actividad aprendí la importancia de validar la calidad de los datos antes de utilizarlos en un sistema de información. También reforcé el uso de archivos CSV y JSON, la instalación de dependencias mediante npm y la integración de librerías externas en aplicaciones web. Además, comprendí cómo identificar problemas de integridad, corregir registros inconsistentes y documentar adecuadamente los cambios realizados. Estas habilidades son fundamentales para desarrollar soluciones organizadas y confiables orientadas al manejo de información.
