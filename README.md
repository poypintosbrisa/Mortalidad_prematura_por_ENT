# Mortalidad prematura por ENT en Argentina y América del Sur (2000–2021)

**Trabajo Final Integrador – UTN**  
**Curso:** Herramientas Básicas para el Análisis de Datos  
**Integrantes:** Azul Rodriguez - Brisa Poy Pintos - María Soledad Schiavi - Gabriela Ferretti  
**Cohorte:** 186376

## Contexto y relevancia

Las enfermedades no transmisibles (ENT), como las cardiovasculares, el cáncer, la diabetes y las enfermedades respiratorias crónicas, representan un desafío para la salud pública. Analizar la mortalidad prematura permite conocer tendencias, reconocer diferencias poblacionales y aportar información para orientar prioridades de prevención y planificación sanitaria. El indicador se vincula con el Objetivo de Desarrollo Sostenible (ODS) 3.4.1.

## Objetivo

Analizar cómo evolucionó la probabilidad estimada de morir entre los 30 años y antes de cumplir 70 por las cuatro categorías de ENT estudiadas, comparando Argentina con los demás países sudamericanos y diferenciando por sexo.

## Fuente y metodología

Se utilizó el [indicador 1F96863 de la OMS](https://data.who.int/indicators/i/C540135/1F96863). El [CSV original](data/raw/1F96863_ALL_LATEST.csv) contiene 12.934 registros y 16 columnas. Se auditaron tipos de datos, nulos y duplicados; se seleccionaron 12 países, 22 años y tres categorías de sexo, obteniendo 792 registros y ocho columnas. Se validaron claves, rangos y límites de incertidumbre. Los valores atípicos detectados mediante el rango intercuartílico se conservaron.

## Herramientas utilizadas

- **Google Colab:** ejecución y documentación del notebook.
- **Python y Pandas:** carga, filtrado, validación, procesamiento y cálculo de KPIs.
- **Matplotlib y Seaborn:** cinco gráficos exploratorios e interpretaciones.
- **Power BI Desktop y DAX:** modelo de datos, medidas, tres KPIs, cuatro gráficos y filtros interactivos.
- **Microsoft Word:** documentación del informe.
- **GitHub:** organización y control de versiones del proyecto; publicación pendiente.

## Resultados y limitaciones

Entre 2000 y 2021, Argentina pasó del 20,0 % al 13,4 % (−33 % relativo; −6,6 puntos porcentuales). En 2021, Guyana registró el máximo regional (25,4 %) y Chile el mínimo (9,4 %). La brecha por sexo en Argentina disminuyó de 11,7 a 5,2 puntos porcentuales. Son estimaciones nacionales, no cantidades de fallecimientos; el análisis es descriptivo y no demuestra causalidad.

## Archivos y reproducción

- [Notebook](notebooks/EDA_mortalidad_ENT.ipynb): abrir en Colab, ejecutar las celdas y cargar el CSV cuando se solicite.
- [Datos procesados](data/processed/mortalidad_ent_sudamerica.csv) y [gráficos](figs/).
- [Captura del dashboard Power BI](dashboard/Dashboard_final.png) y [archivo PBIX](dashboard/Mortalidad_ENT.pbix) e [informe final](informe/Trabajo_Final_Integrador_UTN_actualizado.docx).
- [Dependencias de Python](requirements.txt).

**Atribución:** OMS, indicador 1F96863, licencia CC BY 4.0 según su ficha. Gráficos de elaboración propia.
