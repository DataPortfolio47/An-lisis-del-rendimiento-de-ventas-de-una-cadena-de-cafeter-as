# 📊 Análisis de Ventas y Patrones Operativos en Cafetería


## Contexto del Proyecto

Este proyecto analiza el desempeño de ventas de una cadena ficticia de cafeterías a partir de sus datos transaccionales en un periodo de seis meses. El conjunto de datos incluye 149,116 registros de transacciones de tres sucursales en Nueva York: Astoria, Hell's Kitchen y Lower Manhattan. Además, contiene información sobre fechas y horarios de compra, productos, categorías, cantidades vendidas, precios unitarios e ingresos, entre otros datos. 

El objetivo principal de este proyecto es ayudar a los equipos administrativos de la cadena de cafeterías a entender el comportamiento dinámico de sus ventas. Se busca identificar los productos que mejor se venden, la evolución de sus ingresos a lo largo de seis meses, qué días de la semana y horarios presentan mayor actividad comercial en cada sucursal, entre otros datos relevantes para el negocio.

## 🔍  Principales Hallazgos 
 
En la sucursal de "Lower Manhattan", los ingresos aumentaron de 26,543 dólares en enero a 54,445 dólares en junio, lo que representa un crecimiento acumulado del 105.1%. Además, las categorías de "Coffee" y "Tea" concentraron aproximadamente el 67.2% de las transacciones. "Barista Espresso" lideró el ranking de los 15 tipos de producto analizados, tanto en número de transacciones como en ingresos. 

Por otro lado, se encontró que los lunes registraron la mayor actividad comercial, con aproximadamente 7,136 transacciones. La hora de mayor flujo de actividad fue a las 10:00 a. m., con aproximadamente 6,297 transacciones. Estos resultados ayudan a reconocer patrones temporales de consumo y diferencias en el desempeño de los productos y categorías.

#### Nota: Los resultados de este apartado corresponden a "Lower Manhattan", la sucursal seleccionada durante el análisis. El dashboard permite cambiar la sucursal mediante un filtro interactivo.


## 🛠️ Herramientas Utilizadas

- Microsoft Excel: Usado para explorar y organizar los datos, crear tablas dinámicas, calcular indicadores clave de desempeño (KPIs), elaborar gráficos y desarrollar el dashboard interactivo.

- Tablas dinámicas y segmentación de datos: Resumen y comparación de las ventas por período, categoría, producto, día, horario y ubicación de las sucursales.

- Formato condicional: Se aplicó una semaforización a la tabla de los 15 tipos de producto principales para facilitar la identificación del desempeño relativo de los productos por número de transacciones e ingresos. 


<img width="32" height="32" alt="analisis-de-procesos" src="https://github.com/user-attachments/assets/5103e4ab-e9b2-4d0d-a098-8eed907a5f5f" /> ## Metodología de análisis 


El proceso de este proyecto comenzó con la exploración de un conjunto de datos, que tiene 149,116 registros y 15 campos relacionados con transacciones, fechas, horarios, cantidades, productos, categorías, precios, ingresos y de las tres sucursales de cafeterías. 
Después, organicé en detalle los datos de las cafeterías en tablas dinámicas para analizar diferentes aspectos del negocio: 

- Evolución temporal de las ventas: Agrupé los ingresos por mes para identificar tendencias y calcular la variación porcentual entre enero y junio.
 
- Comportamiento de compra: Analicé el número de transacciones por día de la semana y hora del día para identificar los momentos de mayor actividad de los clientes.
 
- Desempeño de productos y categorías: Comparé el número de transacciones y los ingresos por categoría, además de que creé un ranking de los 15 principales tipos de producto.
 
- Análisis por sucursal: Realicé una segmentación de datos basada en la ubicación de cada sucursal para revisar individualmente el comportamiento de ventas de cada una de las sucursales de cafeterías. 

Con base en estos resultados obtenidos, construí cinco indicadores clave de rendimiento: ingresos totales, número de transacciones, unidades vendidas, ticket promedio y crecimiento de ingresos. Por último, desarrollé un panel interactivo que integra los indicadores, los gráficos y el segmentador de datos.

El resultado es una herramienta de visualización que permite explorar el rendimiento comercial de cada una de las sucursales, reconocer patrones de consumo y convertir los datos transaccionales en información útil para el análisis del negocio. 


