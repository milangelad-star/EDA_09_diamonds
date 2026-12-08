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

[Comenta distribuciones y categorías si las hay.]

### Cuantitativas

[Interpreta centro, variabilidad y valores extremos, con unidades.]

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
