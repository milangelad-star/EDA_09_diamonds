# Informe individual — Auditoría de catálogo de diamantes

**Autor/a:** [Milangela Dell'Aquila]  
**Fecha:** [04-12-2026]  
**Versión de los datos:** `datos/datos.csv`

## 1. Problema de negocio

[¿Qué perfil de precio y calidad puede presentarse sin confundir atributo ordinal, precio ni precisión de las dimensiones?.
*Usuario del informe*: Gerentes y vendedores de joyerias]

## 2. Unidad de observación y alcance
*Unidad de observación*: Cada diamante individual, representado por cada una de las 53,940 filas de la tabla de en un catalogo de inventario.
*Alcance*: 
- Describir tamaño y cobertura, se tiene 53,940 diamantes y 10 variables que describen su precio en USD, peso en quilates (carat), calidad de corte (cut), color (color), claridad (clarity) y medidas físicas (x, y, z, depth, table).
- Delimitación y contexto: Al tratratarse de un catalogo, no deben extrapolarse automáticamente a otros mercados fuera de ese rango. se necesita más datos como lugar y fecha entre otros.
 

## 3. Calidad de datos

[El Dataframe contien 53,940 filas y 10 columnas que describen cada diamante inventariado (segun fuente), no existen valores nulos ni duplicados, se decidio incluir un identificador unico (id) para rastrear posibles valores sospechosos.]

## 4. Clasificación NOIR

| Variable | Escala NOIR | Justificación | Resumen apropiado |
|---|---|---|---|
| [Carat/Quilates] | [Razón] | [Tiene cero real] | [Es una escala de medida masa] |
| [cut] | [Ordinal] | [Tiene cero real] | [Es una escala de medida masa] |
| [color] | [Ordinal] | [Tiene cero real] | [Es una escala de medida masa] |
| [clarity] | [Ordinal] | [Tiene cero real] | [Es una escala de medida masa] |
| [Precio] | [Razón] | [Tiene cero real] | [Es una unidad de valor monerario] |

## 5. EDA univariante

### Cualitativas

- Cut: Fair < Good < Very Good < Premium < Ideal
- Color: J (peor) < I < H < G < F < E < D (mejor)
- Clarity: I1 (peor) < SI2 < SI1 < VS2 < VS1 < VVS2 < VVS1 < IF (mejor)

|  cut     | Frecuencia | Freq. acumulada | Porcentaje (%) | % Acumulado |
|---|---|---|---|---|                                                         
|Fair  |1610 | 1610  |  2.98 | 2.98|
|Good  | 4906 | 6516 |  9.10 |  12.08|
|Very Good | 12082  | 18598|  22.40 | 34.48|
|Premium | 13791  | 32389 |25.57 |  60.05|
|Ideal |  21551 | 53940 | 39.95 |  100.00|

- Analisis descriptivo de Cut: 
[El catalogo contiene diamantes diferenciados por la calidad del corte,
se puede observar que los grupos; Corte Ideal concentra el 40% de los diamantes del catalogo, seguido de Corte Premiun con 26% y el 34% restante, esta distribuido entre las tres categorias cortes Aceptable, Bueno y Muy bueno.  ]

### Cuantitativas
Carat: escala de razón tiene cero real, Quilates
Price (precio): escala de razón tiene cero real, USD

[Interpreta centro, variabilidad y valores extremos, con unidades.]
|  Variable | Media | Mediana | Diferencia Mx-Md |Q1 | Q2 |
|---|---|---|---|---|---|                                                     
|Price  |$3,933 | $2,401  |+$1,532 | $950 |$5,324.25 |
|Carat | 0.7979 ct| 0.70 ct |+0.1 |  0.4 | 1.04 |


- Tanto en precio (price, en USD) como en quilates (carat, en ct), el promedio es mayor que la mediana ($3,933 frente a $2,401 USD en precio, y 0.7979 ct frente a 0.70 ct en masa), lo que evidencia asimetría positiva (sesgo a la derecha) en el catálogo de 53,940 diamantes. 
- En ambos casos, un subconjunto de piezas de mayor tamaño y precio más elevado tira de la media hacia arriba, por lo que la mediana refleja mejor el valor o peso «típico» de un diamante representativo del catálogo, mientras que el promedio captura el impacto de las piedras más grandes y costosas.

## 6. Gráficos
- calidad de cort (cut - variable ordinal): Gráfico de barras horizontales ordenadas jerárquicamente (Fair hasta Ideal) con etiquetas directas de frecuencia absoluta y porcentaje, evitando gráficos circulares o barras desordenadas.

- Precio (price — variable numérica continua con fuerte asimetría derecha): Histograma con intervalos (bins) bien definidos (por ejemplo, tramos de $500 USD) y líneas verticales de referencia para la mediana ($2,401.00 USD) y la media ($3,933.00 USD), evitando dibujar puntos individuales que se solaparían.

- Masa (carat — variable numérica continua con sesgo positivo y picos comerciales): Histograma de alta resolución (binwidth = 0.05 ct) con líneas de mediana (0.70 ct) y media (0.80 ct), que permite distinguir tanto la cola derecha como las concentraciones en pesos comerciales estándar (0.30, 0.50, 0.70, 1.00, 1.50 ct)

Ver en notebook_eda.ipynb

## 7. Hallazgos principales

**Hallazgo 1:**   
* El inventario reúne 53,940 diamantes de corte redondo con 10 variables (carat, cut, color, clarity, depth, table, price, x, y, z), concentrado en calidades superiores de corte (Ideal con 21,551 piezas y Premium con 13,791).
**Hallazgo 2:** 
* Tanto price (media de $3,933.00 USD frente a mediana de $2,401.00 USD, con IQR de $4,374.00 USD entre $950.00 y $5,324.00 USD) como carat (media de 0.80 ct frente a mediana de 0.70 ct, con IQR de 0.64 ct entre 0.40 y 1.04 ct) presentan fuerte asimetría positiva y colas largas hacia piezas de mayor tamaño y valor.
**Hallazgo 3:** 
* Las proporciones (depth con mediana de 61.80% e IQR de 1.50; table con mediana de 57.00% e IQR de 3.00) muestran un núcleo central compacto pese a la dispersión de precios y quilates.
 


## 8. Recomendación y límites

**Recomendación prudente:** 
* Limpieza física y geométrica: Auditar y filtrar o aislar registros con x <= 0, y <= 0 o z <= 0, revisar extremos en y y z, y validar la coherencia de depth con la relación 2 * z / (x + y) antes de publicar fichas o entrenar modelos.

* Métricas robustas en producto: Usar mediana e IQR para rangos de referencia y evaluar el precio segmentando conjuntamente por carat, cut, color y clarity.

**Limitaciones y datos que faltan:** 
* Trazabilidad temporal: No indica la fecha o el periodo en que se registraron los precios ni las transacciones, lo que impide medir inflación, estacionalidad o vigencia actual del mercado.

* Contexto geográfico y de canal: Falta información sobre país, tienda, moneda local o canal de venta (online, mayorista, subasta) más allá de los precios expresados en dólares estadounidenses.

* Certificación y procedencia: No incluye laboratorio gemológico (por ejemplo, GIA o IGI), número de certificado, fluorescencia, simetría ni pulido detallado más allá de cut, color y clarity.

*Información de inventario y demanda: No especifica disponibilidad real, rotación, margen ni demanda por pieza, elementos necesarios para priorizar decisiones de catálogo o reposición.

## 9. Control de versiones

[Resume brevemente qué avances has registrado y qué cambiarías en la siguiente iteración.]
He registrado mejoras en la comprensión del proyecto y organizar por etapas