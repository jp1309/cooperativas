# Radar Cooperativo Ecuador

Dashboard interactivo de Business Intelligence para el sistema cooperativo de ahorro y crédito ecuatoriano, construido con Streamlit y Python.

**Desarrollado por**: Juan Pablo Erraez T.

## Descripcion del Proyecto

Sistema de visualizacion y analisis de datos financieros del sector cooperativo ecuatoriano, basado en informacion publica de la Superintendencia de Economia Popular y Solidaria (SEPS). Permite analisis temporal, comparativo y de indicadores CAMEL de las cooperativas de ahorro y credito.

El dashboard cuenta con 4 modulos principales: panorama del sistema, estructura de balance, analisis de resultados (PyG) y evaluacion CAMEL con indicadores oficiales de la Superintendencia.

## Fuente de Datos

- **Origen**: Superintendencia de Economia Popular y Solidaria (SEPS) - Catalogo Unico de Cuentas
- **Periodo cubierto**: enero 2018-noviembre 2026 (107 meses para balance; 83 meses para PyG/CAMEL)
- **Instituciones**: 259 cooperativas unicas (Segmentos 1, 2, 3 y Mutualistas)
- **Registros**: 25.34 millones (balance) + 2.55 millones (PyG) + 646K (indicadores CAMEL)
- **Formato**: Archivos Parquet optimizados con dtypes category para memoria eficiente

### Estructura de Datos

Archivos en `master_data/`:

| Archivo | Tamano | Registros | Descripcion |
|---------|--------|-----------|-------------|
| `balance.parquet` | 85.2 MiB | 25.34M | Balance General (Activos, Pasivos, Patrimonio) |
| `pyg.parquet` | 19.9 MiB | 2.55M | Estado de Resultados con suma movil 12 meses |
| `indicadores.parquet` | 4.0 MiB | 646K | Indicadores CAMEL oficiales |
| `agg_*.parquet` | 2.8 MB | - | Datos pre-agregados para consultas rapidas |
| `metadata.json` | <1 KB | - | Metadatos de procesamiento |

Columnas principales (balance):
- `cooperativa`: Nombre normalizado de la institucion
- `segmento`: SEGMENTO 1, SEGMENTO 2, SEGMENTO 3, SEGMENTO 1 MUTUALISTA
- `fecha`: Periodo (formato YYYY-MM-DD)
- `codigo`: Codigo contable (1-6 digitos segun nivel jerarquico)
- `cuenta`: Descripcion de la cuenta contable
- `valor`: Monto en USD

## Estructura del Proyecto

```
cooperativas/
├── Inicio.py                              # Pagina principal (multipage app)
├── pages/                                 # Modulos de analisis
│   ├── 1_Panorama.py                     # Vision general del sistema
│   ├── 2_Balance_General.py              # Analisis temporal de balance
│   ├── 3_Perdidas_Ganancias.py           # Estado de resultados (PyG)
│   └── 4_CAMEL.py                        # Indicadores CAMEL oficiales
├── utils/                                 # Utilidades compartidas
│   ├── data_loader.py                    # Carga y validacion de datos
│   └── charts.py                         # Componentes de visualizacion
├── config/
│   └── indicator_mapping.py              # Mapeo de codigos, colores, CAMEL
├── scripts/                               # Scripts de procesamiento ETL
│   ├── procesar_balance_cooperativas.py  # ZIPs CSV → balance.parquet
│   ├── procesar_pyg.py                   # Desacumulacion + suma movil 12M
│   ├── procesar_camel.py                 # Extraccion de pivot cache XLSM
│   ├── procesar_indicadores.py           # ETL desde XLSM (legacy)
│   └── generar_agregados.py             # Genera datos pre-agregados
├── master_data/                           # Datos procesados (Parquet)
├── balances_cooperativas/                 # ZIPs fuente balance (no en repo)
├── indicadores/                           # ZIPs fuente indicadores (no en repo)
├── docs/
│   └── CONTEXTO.md                       # Documentacion tecnica detallada
├── requirements.txt                       # Dependencias
└── .streamlit/config.toml                # Configuracion de tema
```

## Modulos Implementados

### 0. Inicio (Inicio.py)
**Estado**: Completado

Pagina principal con descripcion del sistema, KPIs generales y navegacion a los 4 modulos.

### 1. Panorama del Sistema (1_Panorama.py)
**Estado**: Completado

Vision consolidada del sistema cooperativo con indicadores de mercado y concentracion.

- **KPIs del Sistema**: Activos totales, cartera, depositos, patrimonio, numero de cooperativas
- **Treemaps**: Activos y pasivos con drill-down (Cooperativa → Componentes)
- **Rankings**: Top cooperativas por activos y pasivos
- **Crecimiento YoY**: Variacion anual de cartera y depositos
- Datos pre-agregados para carga rapida (~3.7 MB vs 78 MB)

### 2. Balance General (2_Balance_General.py)
**Estado**: Completado

Analisis profundo de la estructura patrimonial con selector de cuentas jerarquico de 4 niveles.

- **Evolucion Comparativa**: Series temporales de multiples cooperativas con modos Absoluto/Indexado/Participacion
- **Heatmap de Variacion YoY**: Matriz cooperativa x mes con escala de colores divergente
- **Ranking por Cuenta**: Comparacion de valores para cuenta y mes especificos

### 3. Perdidas y Ganancias (3_Perdidas_Ganancias.py)
**Estado**: Completado

Analisis de resultados basado en suma movil de 12 meses para comparabilidad interanual.

- **Evolucion Comparativa**: Series temporales con valores anualizados (valor_12m)
- **Ranking por Cuenta**: Comparacion de cooperativas por cuenta de ingresos/gastos
- Selector jerarquico: Nivel 1 (Gastos/Ingresos) → Nivel 2 (subcuentas)

### 4. Indicadores CAMEL (4_CAMEL.py)
**Estado**: Completado

Indicadores financieros **oficiales de la Superintendencia**, extraidos directamente del pivot cache de los archivos XLSM (37 indicadores en 7 categorias).

| Categoria | Indicadores | Ejemplos |
|-----------|-------------|----------|
| C - Capital | 5 | FK, FI, Capitalizacion Neto |
| A - Calidad de Activos | 3 | Act. Improductivos/Activos, AP/PC |
| A - Morosidad | 7 | Morosidad Total, Consumo, Micro, Inmobiliaria |
| A - Cobertura | 7 | Cobertura Total, Consumo, Micro, Inmobiliaria |
| M - Management | 3 | Gastos Op/Activo, Gastos Op/Margen |
| E - Earnings | 11 | ROE, ROA, Intermediacion, Rendimientos de Cartera |
| L - Liquidez | 1 | Fondos Disponibles / Depositos CP |

Tres pestanas: **Ranking**, **Evolucion Temporal**, **Heatmap Mensual**.

## Pipeline de Procesamiento

### Orden de ejecucion

```bash
cd cooperativas

# 1. Procesar balances desde ZIPs (genera balance.parquet)
python scripts/procesar_balance_cooperativas.py

# 2. Generar datos pre-agregados para Panorama
python scripts/generar_agregados.py

# 3. Extraer staging del ZIP reciente para PyG/CAMEL
python scripts/procesar_indicadores.py

# 4. Procesar PyG incremental (desacumulacion + suma movil 12M)
python scripts/procesar_pyg.py

# 5. Procesar indicadores CAMEL incremental desde pivot cache XLSM
python scripts/procesar_camel.py

# 6. Verificar fecha, consistencia entre salidas y preservacion historica
python scripts/validar_actualizacion.py
```

### Optimizacion de memoria

Los archivos Parquet usan dtypes optimizados para Streamlit Cloud (limite ~1 GB RAM):

| Metrica | Sin optimizar | Optimizado | Reduccion |
|---------|---------------|------------|-----------|
| Balance RAM | 4,736 MB | 500 MB | -89% |
| PyG RAM | 723 MB | 79 MB | -89% |
| **Total** | **5,459 MB** | **579 MB** | **-89%** |

Optimizaciones aplicadas:
- Columnas `ruc` y `nivel` eliminadas (no usadas por la UI)
- Columnas string (`codigo`, `cuenta`) almacenadas como `category` dtype
- Carga selectiva de columnas con `pd.read_parquet(columns=...)`
- `groupby(..., observed=True)` para evitar productos cartesianos de categorías
- PyG y CAMEL reemplazan solo los meses incluidos en el ZIP reciente

## Instalacion y Uso

### Requisitos
- Python 3.8+
- Streamlit 1.28+
- Pandas, NumPy, Plotly, PyArrow

### Instalacion

```bash
cd cooperativas
pip install -r requirements.txt
```

### Ejecucion

```bash
streamlit run Inicio.py --server.port 8502
```

Acceder en: http://localhost:8502

## Despliegue en Streamlit Cloud

La aplicacion esta desplegada en Streamlit Cloud y se actualiza automaticamente con cada push a `main`.

- **Repositorio**: [jp1309/cooperativas](https://github.com/jp1309/cooperativas)
- **Archivo principal**: `Inicio.py`
- **Rama**: `main`

## Actualizacion bajo demanda

No existe una actualizacion programada. El proceso se ejecuta unicamente a
solicitud del propietario. Si ya proporciono el ZIP mensual de estados
financieros (`EEFF-MEN`), el proceso puede hacerse localmente, sin consultar
la SEPS ni usar la VPN. Si hace falta descargar el ZIP desde la SEPS, primero
el propietario debe confirmar que conecto la VPN.

Desde noviembre de 2026 la SEPS rechaza conexiones provenientes de los runners
alojados por GitHub fuera de Ecuador. El workflow se conserva como
`workflow_dispatch` manual y usa un runner Windows
propio con las etiquetas `self-hosted`, `ecuador` y `cooperativas`. La descarga
solo debe iniciarse despues de activar la VPN. El runner no arranca con Windows.
El runner debe tener Python 3.11 o superior disponible como `python`.
Los pasos PowerShell usan `ExecutionPolicy Bypass` solo en el proceso del job;
no modifican la politica permanente de Windows.

El flujo bajo demanda es:

1. Usa el ZIP de Estados Financieros Mensuales entregado por el propietario o,
   si no lo tiene, descargalo del portal de la SEPS tras confirmar la VPN.
2. Abre el ZIP y exige una fecha uniforme y los cuatro segmentos esperados.
   El ZIP de patrimonio tecnico (`PAT`) no es una entrada del dashboard.
3. Si la fecha interna no supera la publicada, termina correctamente sin ETL ni commit.
4. Si existe un mes nuevo, ejecuta los ETL,
   valida todas las salidas y solo entonces crea el commit en `main`.
5. Streamlit Cloud detecta el push. Los loaders incluyen la version fisica de
   cada archivo en la clave de cache para mostrar el nuevo mes inmediatamente.

El parser no presupone que cada segmento tenga una sola hoja o un solo pivot
cache. Selecciona la hoja de Estado Financiero con la fecha mas reciente y une
todos los caches que tengan el esquema contable requerido. Esto protege el
Segmento 3 frente al formato dividido que la SEPS introdujo en octubre de 2026.

La URL anual puede seguir siendo la misma aunque su contenido no haya avanzado.
Por eso un HTTP 200 o una descarga completa no prueban que exista un mes nuevo;
la fecha valida es la que se encuentra dentro de los XLSM del ZIP.

### Diagnostico rapido

```bash
# Ultimas ejecuciones
gh run list --workflow "Actualizar datos SEPS" --repo jp1309/cooperativas --limit 10

# Ejecutar bajo demanda, solo después de confirmar que la VPN está activa
gh workflow run "Actualizar datos SEPS" --repo jp1309/cooperativas

# Comprobar que el runner ecuatoriano esta conectado
gh api repos/jp1309/cooperativas/actions/runners \
  --jq '.runners[] | {name,status,busy,labels:[.labels[].name]}'

# Pruebas de las defensas
python -m unittest discover -s tests -v
```

El 22 de noviembre de 2026 se publico el corte oficial `2026-10-31` y se migro
la ejecucion al runner ecuatoriano por el bloqueo geografico de la SEPS.

## Notas Tecnicas

### Normalizacion de nombres
- Prefijo "COOPERATIVA DE AHORRO Y CREDITO" removido
- LIMITADA → LTDA en todas las fuentes
- Mutualistas: nombres cortos expandidos a nombre completo
- 8 correcciones manuales para consistencia entre balance e indicadores

### Unificacion de segmentos
Cooperativas que cambiaron de segmento a lo largo del tiempo (70+) toman el segmento de su ultimo dato disponible, asegurando un unico segmento por cooperativa en todo el periodo.

### Indicadores CAMEL - Pivot Cache
- Los archivos XLSM son ZIPs con XML interno (pivot cache)
- El numero del cache varia entre anos (cache3 en 2021/2023, cache4 en otros)
- Valores almacenados como ratios (0-1), la UI multiplica por 100 para porcentajes
- Deteccion automatica del cache correcto via campos marcadores (I28_ROE, I29_ROA)

## Tecnologias Utilizadas

- **Python 3.8+**: Lenguaje principal
- **Streamlit 1.28+**: Framework de dashboard interactivo
- **Pandas**: Manipulacion y analisis de datos
- **Plotly**: Visualizaciones interactivas
- **PyArrow**: Lectura eficiente de archivos Parquet
- **NumPy**: Operaciones numericas

## Autor

**Juan Pablo Erraez T.**

Desarrollado con asistencia de Claude AI (Anthropic).

---

**Nota**: Este proyecto utiliza datos publicos de la Superintendencia de Economia Popular y Solidaria del Ecuador.
