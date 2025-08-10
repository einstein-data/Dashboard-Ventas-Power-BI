# 📊 Dashboard Analítico de Ventas | Power BI

## 🎯 Descripción del Proyecto

Dashboard interactivo desarrollado en **Power BI** para análisis integral de performance de ventas, identificación de tendencias de mercado y optimización de estrategias comerciales basadas en datos.

## 💼 Caso de Negocio

Análisis de datos de ventas de una empresa de ventas con **300 transacciones**, **8 productos** y **6 vendedores** durante el período 2024-2025, con el objetivo de:

- Identificar productos de mayor rentabilidad
- Evaluar performance comercial por vendedor
- Detectar patrones estacionales de demanda
- Optimizar estrategias de categorías de producto

## 📈 Métricas Clave (KPIs)
| Métrica | Valor | Descripción |
|---------|-------|-------------|
| **Total Ingresos** | $588,645 | Facturación total del período |
| **Unidades Vendidas** | 1,652 | Volumen total de productos |
| **Transacciones** | 300 | Número de operaciones comerciales |
| **Ticket Promedio** | $1,962 | Valor promedio por transacción |

## 🛠️ Stack Tecnológico

- **Power BI Desktop** - Desarrollo de visualizaciones
- **DAX** - Lenguaje de medidas calculadas
- **Power Query** - ETL y transformación de datos
- **Excel/CSV** - Fuente de datos
- **Git/GitHub** - Control de versiones

## 📊 Visualizaciones Implementadas

### 1. **KPI Cards**

- Métricas principales en tiempo real
- Formato profesional con códigos de color

### 2. **Gráfico de Barras Horizontales**

- Top productos por ingresos
- Ordenamiento automático descendente
- **Insight**: Laptop X15 genera 37% de ingresos totales

### 3. **Gráfico Circular**

- Distribución por categorías de producto
- Etiquetas con porcentajes
- **Insight**: Tecnología domina con 57.7% del mercado

### 4. **Gráfico de Líneas**
- Tendencia mensual de ventas
- Identificación de estacionalidad
- **Insight**: Picos de venta en Q1 y Q3

### 5. **Tabla de Performance**

- Ranking de vendedores
- Métricas de productividad individual
- **Insight**: Ana Torres lidera con $88,250 en ventas

## 🔍 Insights Principales

### 📊 Por Producto

- **Laptop X15**: Producto estrella ($218,450 - 37.1%)
- **Refrigeradora XL**: Segundo lugar ($167,400 - 28.4%)
- **Smartphone Z5**: Completó el top 3 ($116,000 - 19.7%)

### 🏢 Por Categoría  

- **Tecnología**: Categoría líder (57.7% participación)
- **Electrodomésticos**: Segundo segmento (32.6%)
- **Muebles**: Oportunidad de crecimiento (9.7%)

### 👥 Por Vendedor

- **Ana Torres**: Top performer (15.0% de ventas totales)
- **Juan Pérez**: Performance consistente (14.2%)
- Oportunidad de capacitación en vendedores de menor rendimiento

## 💡 Medidas DAX Desarrolladas

// Medida principal de ingresos
Total Ingresos = SUM('dataset_ventas'[Ingresos])

// Cálculo de unidades totales
Total Unidades = SUM('dataset_ventas'[Cantidad])

// Conteo de transacciones
Transacciones = COUNTROWS('dataset_ventas')

// Ticket promedio calculado
Ticket Promedio = DIVIDE([Total Ingresos], [Transacciones])

## 🚀 Cómo Ejecutar

### Pre requisitos

- Power BI Desktop (versión gratuita)
- Sistema operativo Windows 10+

### Pasos de Instalación

2. **Abrir archivo .pbix**

   - Doble clic en `Dashboard_Ventas_2024-2025.pbix`
   - Power BI Desktop se ejecutará automáticamente

3. **Explorar dashboard**

   - Utilizar filtros interactivos
   - Hacer drill-down en visualizaciones
   - Exportar insights en PDF/PowerPoint

## 📬 Contacto

**Einstein Carrera Chavez **
