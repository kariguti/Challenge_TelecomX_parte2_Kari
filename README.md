# Challenge_TelecomX_parte2_Kari
El Desafío Telecom X parte 2 ofrece una oportunidad única para aplicar conocimientos fundamentales de estadística, regresión lineal y machine learning, además de habilidades esenciales en ciencia de datos, en un escenario empresarial real.
# Informe Final – Telecom X: Factores que Influyen en la Cancelación de Clientes (Churn)

El churn (cancelación de servicios) es un indicador crítico para Telecom X, con impacto directo en ingresos y rentabilidad. Este análisis busca:

Identificar los factores clave que impulsan la cancelación.

Proponer estrategias basadas en datos para mejorar la retención.

Optimizar la asignación de recursos en campañas de fidelización.

Metodología: Se emplearon dos modelos de machine learning (Regresión Logística y Random Forest) para garantizar robustez en los hallazgos.

Metodología
Modelos Utilizados
Modelo	Ventajas	Limitaciones
Regresión Logística	Interpretabilidad de coeficientes	Sensible a escala de datos
Random Forest	Captura relaciones no lineales	Menos interpretable

Métricas de Evaluación
Exactitud (Accuracy): Porcentaje de predicciones correctas.

Precisión/Recall: Balance entre falsos positivos y negativos.

F1-score: Media armónica de precisión y recall.

ROC-AUC: Capacidad de distinguir entre clases.


Resultados

Factores Clave según Regresión Logística
Variable	Coeficiente	Impacto en Churn
AntiguedadMeses	-1.42	📉 A mayor antigüedad, menor riesgo
TipoInternet_Fiber optic	+0.598	📉 Fibra óptica aumenta el churn
CargoTotal	+0.674	📉 Gasto alto = mayor riesgo
TipoContrato_Two year	-0.57	📌 Contratos largos reducen churn

Factores Clave según Random Forest

Las tres variables con mayor importancia:

CargoTotal (17.6%)
AntiguedadMeses (15.8%)
CargoMensual (13.7%)

En ambos modelos se observa que la antigüedad, gasto total y tipo de contrato son determinantes.

Comparación de Modelos
Métrica	Regresión Logística	Random Forest
Accuracy	80%	78%
Precision (Churn)	64%	61%
Recall (Churn)	54%	49%
ROC-AUC	0.84	0.82
Conclusión:

La Regresión Logística supera ligeramente en métricas globales.

Random Forest valida la robustez de los factores identificados.

Estrategias de Retención
🔹 Para clientes nuevos
Ofertas de bienvenida y descuentos

Monitoreo proactivo de usuarios con fibra óptica.

🔹 Para clientes existentes
Incentivos por contratos largos asi se reduce la cancelacion del servicio

Alertas tempranas para clientes con CargoTotal elevado.

🔹 Optimización operacional
Promoción de pagos automáticos para reducir churn asociado a factura electrónica.

Programas de lealtad basados en antigüedad.

Conclusión
Factores críticos: Antigüedad (<12 meses), fibra óptica, contratos mensuales y alto gasto total.

Acciones clave: Combinar tácticas preventivas (ofertas tempranas) con retención reactiva (intervención en clientes de riesgo).

Impacto esperado: Reducción del churn en 5-10% en el próximo trimestre.
