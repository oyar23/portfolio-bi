# Dashboard de Análisis de Portafolio

Plataforma profesional de BI para análisis de performance de portafolio personal.

## Arquitectura
- **ETL**: Python + yfinance
- **Visualización**: Power BI + DAX
- **Modelo de Datos**: Esquema Estrella

## Estructura
- `scripts/etl.py` - Extracción y transformación de datos
- `data_output/` - Archivos CSV para Power BI
- `portafolio.pbix` - Dashboard principal