# Entendimiento del negocio

## 1. Problema y contexto
Cuando un empleado deja la empresa, cubrir su puesto cuesta tiempo y recursos: hay que buscar, contratar y preparar a otra persona. La empresa quiere saber, a partir de la información que ya registra de cada empleado, si este corre riesgo de irse.

Los datos provienen del dataset ficticio [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset), creado por científicos de datos de IBM. Contiene características de cada empleado y si se fue o no.

## 2. Decisión que apoya el modelo
El modelo ayudará a Recursos Humanos a identificar qué empleados conviene atender primero, para intentar que no abandonen la empresa. Es un apoyo: no toma decisiones por sí solo, y el seguimiento debe ser respetuoso y poco invasivo.

También se busca conocer qué variables pesan más en la predicción del riesgo.

## 3. Costo de los errores
- **No detectar a alguien que se va:** la empresa pierde la oportunidad de actuar y asume el costo de reemplazarlo.
- **Marcar a alguien que no se iba:** se invierte tiempo en un seguimiento que no era necesario.

Se considera más costoso el primer error. Aun así, demasiadas falsas alarmas harían que el modelo dejara de ser útil.

## 4. Métrica de éxito
Solo alrededor del 16% de los empleados del dataset se fue. Un modelo que siempre prediga "se queda" acertaría cerca del 84% sin detectar a nadie, por lo que accuracy no basta.

El modelo se juzgará principalmente con PR-AUC, además de recall, precisión y F1. ROC-AUC servirá de referencia. El resultado se comparará contra una línea base.

## 5. Objetivo técnico
Entrenar un modelo de clasificación binaria que prediga la variable `Attrition` y entregue una probabilidad de salida por empleado. Se comparará un modelo simple contra uno más complejo, dando importancia a poder explicar los resultados.

## 6. Supuestos, límites y riesgos
- Los datos son ficticios, así que las conclusiones no se pueden trasladar a una empresa real.
- Son pocos casos: 1,470 empleados, de los cuales 237 se fueron.
- No se indica en qué periodo ocurrieron las salidas.
- Que una variable pese en el modelo no prueba que cause la salida.

## 7. Ética
La puntuación de riesgo solo debe usarse para apoyar y retener al empleado, nunca para sancionarlo o negarle oportunidades. Solo Recursos Humanos debe ver los resultados individuales. Género, edad y estado civil son variables sensibles: se analizarán y se comparará el modelo con y sin ellas antes de decidir si se usan. No se harán suposiciones sobre hijos o embarazo, porque los datos no los registran.
