# Análisis comercial de ventas con Power BI

## Objetivo del proyecto

Desarrollar un dashboard interactivo que permita evaluar el rendimiento comercial de una empresa de productos tecnológicos, identificar tendencias de facturación y analizar las ventas por categoría, sucursal y canal de comercialización.

El proyecto utiliza datos ficticios con fines educativos.

## Dataset

El proyecto utiliza un archivo Excel que contiene:

- 240 registros de ventas.
- 8 productos.
- 12 clientes.
- 3 sucursales.

[Descargar dataset original](Practica_01_PowerBI.xlsx)

## Preguntas de negocio

- ¿Qué mes presenta la mayor facturación?
- ¿Qué categoría genera mayores ingresos?
- ¿Qué canal de venta tiene menor participación en la facturación?
- ¿Qué sucursal tiene el mayor ticket promedio?

## Dashboard

![Dashboard comercial de ventas](dashboard.png)

## Herramientas utilizadas

- Microsoft Power BI Desktop
- Power Query
- DAX
- Microsoft Excel
- Modelado relacional de datos

## Proceso de desarrollo

- Importación de datos desde Excel.
- Limpieza y transformación mediante Power Query.
- Eliminación de espacios innecesarios.
- Revisión de tipos de datos.
- Implementación de un esquema estrella.
- Creación de una tabla calendario.
- Definición de relaciones uno a muchos.
- Desarrollo de 10 medidas DAX.
- Diseño de visualizaciones y filtros interactivos.

## Modelo de datos

**Tabla de hechos:**

- Ventas.

**Tablas de dimensiones:**

- Productos.
- Clientes.
- Sucursales.
- Calendario.

## Principales indicadores

| Indicador | Resultado |
|---|---:|
| Facturación total | $113.566.000 |
| Total de ventas | 240 |
| Unidades vendidas | 712 |
| Ticket promedio | $473.192 aprox. |
| Clientes únicos | 12 |

## Medidas DAX

Algunas de las medidas desarrolladas:

### Total Ventas

    Total Ventas = COUNTROWS(Ventas)

### Facturación Total

    Facturacion Total =
    SUMX(
        Ventas,
        Ventas[precio_unitario] * Ventas[cantidad]
    )

### Ticket Promedio

    Ticket Promedio =
    DIVIDE([Facturacion Total], [Total Ventas])

### Total Clientes

    Total Clientes =
    DISTINCTCOUNT(Ventas[codigo_cliente])

## Principales hallazgos

- Mayo fue el mes con mayor facturación, alcanzando $28.791.000.
- Computación fue la categoría con mayores ingresos.
- El canal telefónico presentó la menor participación en la facturación, con un 24,76%.
- Las Breñas registró el mayor ticket promedio, con aproximadamente $582.590 por venta.

## Conclusiones de negocio

Los resultados obtenidos permitirían a la empresa:

- Evaluar la disponibilidad de productos de computación.
- Investigar las causas de la menor facturación del canal telefónico.
- Analizar los factores que explican el mayor ticket promedio de la sucursal Las Breñas.

## Cómo explorar el proyecto

1. Descargar el archivo .pbix y el dataset Excel del repositorio.
2. Abrir el archivo .pbix con Microsoft Power BI Desktop.
3. Actualizar la ruta del archivo Excel si fuera necesario.
4. Explorar los gráficos y utilizar los filtros de mes y sucursal.

## Autor

**Renzo González Machuca**

Estudiante de Licenciatura en Informática - Universidad Siglo 21.

[Perfil de LinkedIn](https://www.linkedin.com/in/renzo-gonzalez-machuca/)
