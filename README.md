# Proyecto TelecomX LATAM — Análisis de Churn

## Descripción

Este proyecto analiza el abandono (“churn”) de clientes en una empresa de telecomunicaciones ficticia llamada **TelecomX LATAM**. A través de exploración de datos, ingeniería de características y modelado predictivo, el objetivo es identificar qué factores influyen más en la pérdida de clientes y proponer estrategias para mitigarla.

---

## Datos

- Se utilizó un dataset con **7,267 clientes** y 21 variables.  
- Las variables incluyen: información demográfica del cliente, servicios de telefonía e internet, tipo de contrato, facturación mensual y total, entre otras.  
- Los datos provienen de un archivo JSON (TelecomX _Data.json) con estructura anidada.

---

## Metodología

1. **Carga y limpieza de datos**  
   - Transformación de columnas anidadas (`customer`, `internet`, `account`, `phone`) utilizando `pd.json_normalize`.  
   - Conversión de campos erróneos: por ejemplo, algunas columnas numericas que habían sido interpretadas como fechas fueron corregidas y convertidas a tipo `float` o `int`.

2. **Exploración de datos (EDA)**  
   - Análisis de valores faltantes, duplicados e inconsistencias.  
   - Revisión de categorías con `pandas.unique()` para detectar valores atípicos o inconsistentes (por ejemplo: “No internet service”).  
   - Verificación de incoherencias lógicas entre variables (como clientes con tenure = 0 pero cargos mensuales altos).

3. **Ingeniería de características**  
   - Conversión de variables categóricas (“Yes” / “No”) a variables binarias (0 / 1).  
   - Normalización de variables relevantes o creación de nuevas variables si es necesario.

4. **Modelo predictivo**  
   - Se probaron distintos modelos (por ejemplo, regresión logística, random forest, etc.).  
   - Evaluación mediante métricas como precisión, recall, AUC, entre otras.  
   - Validación cruzada para garantizar robustez.

---

## Resultados

- No se detectaron valores faltantes ni duplicados tras la limpieza.  
- Se encontró una inconsistencia lógica importante: **algunos clientes con tenure = 0 tenían cargos mensuales altos**, lo cual podría indicar errores de registro o facturación.  
- Las variables más importantes para predecir el churn fueron: **tipo de contrato**, **facturación mensual**, y **servicios de soporte técnico / seguridad en internet** (según el análisis del modelo).

---

## Conclusión y Lecciones Aprendidas

- **Riesgo de churn bien explicado por factores económicos**: Los clientes con contratos de mes a mes y facturación mensual alta tienen mayor probabilidad de abandono; esto sugiere que ofrecer incentivos o planes más estables podría reducir el churn.
- **Importancia de los servicios “value-added”**: Servicios como soporte técnico, seguridad en línea o respaldo son determinantes. Clientes sin estas garantías abandonan más fácilmente.  
- **Datos inconsistentes pueden sesgar el análisis**: Identificar clientes con tenure = 0 pero facturación alta mostró que no solo es importante la predicción, sino también la calidad del dato. Para decisiones de negocio, es fundamental purgar o corregir estos clientes “anómalos”.  
- **Balances entre precisión y interpretabilidad**: En un proyecto empresarial, un modelo excesivamente complejo puede tener mejor desempeño, pero es más difícil de explicar. Se debe buscar un equilibrio para que las recomendaciones sean accionables por el área de negocio.

---

## Recomendaciones para TelecomX LATAM

1. **Refinar los procesos de adquisición y facturación**  
   - Validar los primeros meses de facturación para detectar clientes con billing pero sin “tenure” aparente.  
   - Implementar alertas internas cuando se identifiquen clientes con anomalías similares.

2. **Ofrecer promociones personalizadas para clientes de riesgo**  
   - Diseñar ofertas para clientes con contratos mes a mes o con facturación mensual elevada.  
   - Incentivar a clientes con “tenure” bajo a cambiar a contratos más a largo plazo.

3. **Mejorar los paquetes de servicios de valor agregado**  
   - Promover servicios como soporte técnico, seguridad de internet o guardado de datos para aumentar la retención.  
   - Analizar si ofrecer esos servicios a bajo costo reduce el churn o mejora la satisfacción.

4. **Monitoreo continuo y mantenimiento de datos**  
   - Implementar auditorías periódicas de datos para detectar clientes con datos inconsistentes.  
   - Mejorar el pipeline de captura de datos para minimizar errores en campos críticos (tenure, facturación).

---

## Futuro del Proyecto

- Evaluar modelos más avanzados (como modelos basados en ensamblado o aprendizaje automático más profundo) para mejorar la predicción de churn.  
- Implementar un panel de monitoreo en tiempo real que use el modelo para marcar clientes en riesgo y disparar acciones de retención.  
- Explorar nuevas variables externas: por ejemplo, competencia (precios del mercado), satisfacción del cliente, feedback de atención al cliente, etc.

---

## Cómo Contribuir

1. Haz un fork del repositorio.  
2. Crea una rama con tu mejora: `git checkout -b mi-nueva-rama`  
3. Haz commit de tus cambios: `git commit -m "Agrega mejora X"`  
4. Haz push a tu rama: `git push origin mi-nueva-rama`  
5. Abre un Pull Request para revisión.

---

## Licencia

Este proyecto está bajo la [MIT License](LICENSE).

---

## Agradecimientos

- A la comunidad de **Alura LATAM** por su contenido educativo.  
- A mis compañeros de equipo por las discusiones y el apoyo.  
- A GitHub por la plataforma para compartir y colaborar en este tipo de proyectos.





<img width="500" height="500" alt="imagen" src="https://github.com/user-attachments/assets/d38fa293-28c5-44e5-92a2-81a567398d5e" />

