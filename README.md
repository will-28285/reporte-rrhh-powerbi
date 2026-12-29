# Reporte de Recursos Humanos – Power BI

Dashboard interactivo para analizar la planilla, las horas trabajadas y el ausentismo de 20 empleados.

> Proyecto de portafolio elaborado con datos de práctica. VERY SAC es la empresa del caso de estudio.

## Vista previa

### Inicio
![Inicio](img/inicio.png)

### Planilla
![Planilla](img/planilla.png)

### Horas y ausentismo
![Horas y ausentismo](img/horas.png)

## Preguntas que responde

- ¿Cuánto se paga en total y cómo se reparte entre las categorías?
- ¿Quiénes tienen el mayor y el menor pago por hora?
- ¿Qué empleados y categorías acumulan más horas de falta?
- ¿Qué porcentaje de las horas programadas no se cumple?

## Resultados principales

- La planilla suma **S/ 62,781**, con un sueldo promedio de **S/ 3,139.05**.
- Administración concentra el **55.4 %** del monto total.
- El ausentismo general es de **7.5 %**: 160 horas de falta sobre 2,126 programadas.
- La categoría Gerente tiene el ausentismo más alto, con **13.7 %**. Finanzas tiene el más bajo, con **1.6 %**.
- Dos empleados, Javier y Miguel, suman **75 de las 160** horas de falta (47 %).

## Medidas DAX principales

```dax
CANTIDAD DE EMPLEADOS = DISTINCTCOUNT ( Planilla[Cod] )

PROMEDIO DE SUELDO = DIVIDE ( [TOTAL DE PLANILLA], [CANTIDAD DE EMPLEADOS] )

HORAS DE FALTA = SUM ( Planilla[Faltas Reales] )

% AUSENTISMO = DIVIDE ( [HORAS DE FALTA], [HORAS PROGRAMADAS] )
```

## Calidad de los datos

Durante la validación se corrigieron dos problemas:

1. **Nombres repetidos:** dos empleados se llaman Marco y los gráficos los sumaban como una sola persona. La columna `Nombre Empleado` agrega el código cuando un nombre se repite.
2. **Horas extra restadas de las faltas:** un empleado trabajó más horas de las programadas y generaba una falta negativa. Las columnas `Faltas Reales` y `Horas Extra` separan ambos casos.

```dax
Faltas Reales = MAX ( Planilla[Programadas] - Planilla[Dictadas], 0 )

Horas Extra = MAX ( Planilla[Dictadas] - Planilla[Programadas], 0 )
```

## Herramientas utilizadas

- **Power Query:** unión de dos tablas de horas, separación de columnas y cambio de tipos de datos
- **Modelo de datos:** relación de uno a varios entre Categoría y Planilla
- **DAX:** medidas y columnas calculadas
- **Visualización:** tarjetas, gráficos de columnas y anillos, segmentadores y botones de navegación

## Cómo abrirlo

1. Descarga el archivo `Reporte_RRHH.pbix`.
2. Ábrelo con [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop) (gratuito, para Windows).

Los datos ya están incluidos en el archivo. El botón **Actualizar** no funcionará, porque requiere el Excel de origen.

## Autor

**William Yaranga Paquiyauri**
