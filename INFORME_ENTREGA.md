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
|  Variable | Media | Mediana | Diferencia Mx-Md |Q1 | Q2 !
|---|---|---|---|---|---|                                                     
|Price  |$3,933 | $2,401  |+$1,532 | $950 |$5,324.25 |
|Carat | 0.7979 ct|   0.70 ct |+0.1 |  0.4 | 1.04 |


- Tanto en precio (price, en USD) como en quilates (carat, en ct), el promedio es mayor que la mediana ($3,933 frente a $2,401 USD en precio, y 0.7979 ct frente a 0.70 ct en masa), lo que evidencia asimetría positiva (sesgo a la derecha) en el catálogo de 53,940 diamantes. 
- En ambos casos, un subconjunto de piezas de mayor tamaño y precio más elevado tira de la media hacia arriba, por lo que la mediana refleja mejor el valor o peso «típico» de un diamante representativo del catálogo, mientras que el promedio captura el impacto de las piedras más grandes y costosas.

## 6. Gráficos

[Incluye o referencia los gráficos del notebook y escribe una lectura de cada uno.]

## 7. Hallazgos principales

**Hallazgo 1:** [completar]  
**Hallazgo 2:** [completar]  
**Hallazgo 3:** [opcional]

## 8. Recomendación y límites

**Recomendación prudente:** [completar]  
**Limitaciones y datos que faltan:** [completar]

## 9. Control de versiones

[Resume brevemente qué avances has registrado y qué cambiarías en la siguiente iteración.]
