# 📊 Análisis de Ventas y Patrones Operativos en Cafetería


## Contexto del Proyecto

Este proyecto analiza el desempeño de ventas de una cadena ficticia de cafeterías a partir de sus datos transaccionales en un periodo de seis meses. El conjunto de datos incluye 149,116 registros de transacciones de tres sucursales en Nueva York: Astoria, Hell's Kitchen y Lower Manhattan. Además, contiene información sobre fechas y horarios de compra, productos, categorías, cantidades vendidas, precios unitarios e ingresos, entre otros datos. 

El objetivo principal de este proyecto es ayudar a los equipos administrativos de la cadena de cafeterías a entender el comportamiento dinámico de sus ventas. Se busca identificar los productos que mejor se venden, la evolución de sus ingresos a lo largo de seis meses, qué días de la semana y horarios presentan mayor actividad comercial en cada sucursal, entre otros datos relevantes para el negocio.

## 🔍  Principales Hallazgos 
 
En la sucursal de "Lower Manhattan", los ingresos aumentaron de 26,543 dólares en enero a 54,445 dólares en junio, lo que representa un crecimiento acumulado del 105.1%. Además, las categorías de "Coffee" y "Tea" concentraron aproximadamente el 67.2% de las transacciones. "Barista Espresso" lideró el ranking de los 15 tipos de producto analizados, tanto en número de transacciones como en ingresos. 

Por otro lado, se encontró que los lunes registraron la mayor actividad comercial, con aproximadamente 7,136 transacciones. La hora de mayor flujo de actividad fue a las 10:00 a. m., con aproximadamente 6,297 transacciones. Estos resultados ayudan a reconocer patrones temporales de consumo y diferencias en el desempeño de los productos y categorías.

**Nota:** Los resultados de este apartado corresponden a "Lower Manhattan", la sucursal seleccionada durante el análisis. El dashboard permite cambiar la sucursal mediante un filtro interactivo.


## 🛠️ Herramientas Utilizadas

- **Microsoft Excel:** Usado para explorar y organizar los datos, crear tablas dinámicas, calcular indicadores clave de desempeño (KPIs), elaborar gráficos dinámicos y desarrollar el dashboard interactivo.

- **Tablas dinámicas y segmentación de datos:** Resumen y comparación de las ventas por período, categoría, producto, día, horario y ubicación de las sucursales.

- **Formato condicional:** Se aplicó una semaforización a la tabla de los 15 tipos de producto principales para facilitar la identificación del desempeño relativo de los productos por número de transacciones e ingresos. 

## 🧠 Metodología de análisis


El proceso de este proyecto comenzó con la exploración de un conjunto de datos, compuesto por 149,116 registros y 15 campos relacionados con transacciones, fechas, horarios, cantidades, productos, categorías, precios e ingresos.
Después, utilicé tablas dinámicas, gráficos dinámicos y filtros para resumir, organizar y analizar diferentes aspectos del negocio: 

- **Evolución temporal de las ventas:** Agrupé los ingresos por mes para identificar tendencias y calcular la variación porcentual entre enero y junio.
 
- **Comportamiento de compra:** Analicé el número de transacciones por día de la semana y hora del día para identificar los períodos de mayor actividad comercial.

- **Desempeño de productos y categorías:** Analicé la cantidad de transacciones por categoría de producto usando una tabla dinámica y su gráfico correspondiente. También hice un ranking de los 15 tipos de producto según su número de transacciones. Comparé los ingresos generados por cada uno para evaluar su desempeño comercial. 
 
- **Análisis por sucursal:** Realicé una segmentación de datos basada en la ubicación de cada sucursal para revisar individualmente el comportamiento de ventas de cada una de las sucursales de las cafeterías. 

Con base en estos resultados obtenidos, construí cinco indicadores clave de rendimiento: ingresos totales, número de transacciones, unidades vendidas, ticket promedio y crecimiento de ingresos. Por último, desarrollé un panel interactivo que integra los indicadores, los gráficos y el segmentador de datos.


## 📊 Visualización de resultados 

### Dashboard general: indicadores clave y rendimiento de ventas

<img src="Imágenes/Dashboard-overview.png" alt="Vista general del dashboard" width="850">
<img src="Imágenes/Dashboard-overview_2.png" alt="Vista general del dashboard_2" width="850">

Esta visualización muestra los cinco KPIs principales: ingresos totales, número de transacciones, unidades vendidas, ticket promedio y crecimiento de ingresos. También incluye gráficos de evolución mensual, actividad por día y hora y transacciones por categoría. También hay un filtro interactivo para consultar cada sucursal. El objetivo es ofrecer una visión general del desempeño comercial y ayudar a comparar las diferentes ubicaciones.


### Evolución mensual de los ingresos

<img src="Imágenes/Gráfico-de-ingresos-mensuales.png" alt="Gráfico de ingresos mensuales" width="450">

Este gráfico de líneas muestra cómo han cambiado los ingresos entre enero y junio del año 2023. Se puede ver una tendencia en aumento durante los últimos meses del período, pasando de 27,000 dólares en enero a 54,000 dólares en junio.
Esta comparación ayuda a identificar cómo han evolucionado los ingresos durante un periodo de seis meses. También brinda información para evaluar el desempeño comercial y explorar posibles oportunidades de crecimiento.


### Patrones de actividad comercial por días y horas

<img src="Imágenes/Gráficos-de-actividad-por-días-horas.png" alt="Gráfico de actividad por días y horas" width="800">

Estos gráficos de barras muestran los períodos de mayor actividad comercial. Los lunes tuvieron el mayor número de transacciones. A las 10:00 a. m., se observó el horario de mayor actividad. Se puede usar esta información como referencia para mejorar la planificación de turnos del personal, la disponibilidad de productos y la organización de las operaciones diarias.


### Productos destacados: análisis del top 15

<img src="Imágenes/Tabla-top-15-productos-destacados.png" alt="Tabla top 15 de productos destacados" width="450">

La tabla muestra los 15 productos principales con más presencia en el análisis. También indica el número de transacciones y los ingresos generados de los productos. “Barista Espresso” ocupa la primera posición, con 5,320 transacciones y 31,051 dólares generados en ingresos.
Además, se agregó un sistema de semaforización mediante formato condicional para distinguir visualmente los productos según su rendimiento en ambas métricas. 


### Conclusiones principales

A partir del análisis realizado, se identificaron las siguientes conclusiones:  

- **Crecimiento de ingresos:** “Lower Manhattan” tuvo el mayor aumento con un 105.1% en sus ingresos entre enero y junio de 2023, mostrando una evolución positiva durante el período analizado.

- **Concentración de ingresos por categoría:** “Coffee” y “Tea” representaron aproximadamente el 67.2% de los ingresos de “Lower Manhattan”, siendo las categorías con mayor contribución comercial. También en otras sucursales como "Astoria" y "Hell's Kitchen" las categorías de producto “Coffee” y “Tea” representaron la mayor cantidad de transacciones.   

- **Productos destacados:** “Barista Espresso” lideró el Top 15, con 5,320 transacciones y 31,051 dólares en ingresos. Sin embargo, otros productos, como “Hot Chocolate”, también generaron ingresos importantes a pesar de tener un menor número de transacciones.

- **Patrones temporales:** Los lunes a las 10:00 a. m. (Lower Manhattan) concentraron los mayores niveles de actividad comercial, lo que muestra patrones de consumo que pueden ser útiles para la planificación operativa. Otro punto a destacar es que en todas las sucursales las 10:00 a.m. concentraron los mayores niveles de actividad comercial. 
  
- **Diferencias entre sucursales:** “Hell's Kitchen” tuvo los mayores ingresos totales, con 236,511 dólares, seguida de “Astoria” y “Lower Manhattan”. Esto ayuda a identificar las diferencias en el desempeño comercial de cada sucursal.


 ### Oportunidades de mejora

A partir de los hallazgos obtenidos, se identifican varias oportunidades que pueden ayudar a mejorar la gestión comercial de la cadena de cafeterías.

- **Optimización de inventario:** Priorizar el seguimiento de las categorías y productos que más aportan a los ingresos. Esto ayuda a mantener una buena disponibilidad y reduce los posibles faltantes.

- **Planificación operativa:** Usar los patrones de actividad por día y horario para organizar los turnos del personal y distribuir mejor los recursos durante las horas de mayor demanda.

- **Estrategias comerciales:** Examinar los productos que generan ingresos significativos con un menor número de transacciones. Esto permite evaluar oportunidades de promoción y estrategias de venta adicional.

- **Evaluación de sucursales:** Profundizar en las diferencias de rendimiento entre sucursales. Esto ayuda a identificar prácticas que se puedan replicar en otras ubicaciones.











