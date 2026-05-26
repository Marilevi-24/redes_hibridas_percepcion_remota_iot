```markdown
**Title**: Redes Híbridas de Percepción Remota: Integración de Datos Satelitales con IoT Terrestre para Análisis Ambiental Avanzado

**Description**: El proyecto presenta una arquitectura híbrida que integra datos de percepción remota satelital con redes IoT terrestres para potenciar el monitoreo ambiental avanzado. Mediante fusión multi-sensor adaptativa en edge-cloud, NTN y protocolos de conectividad inteligente, se logra cobertura ubicua, baja latencia y alta precisión en detección de eventos. Los resultados demuestran mejoras significativas en cobertura (98.7%), latencia (8.4s) y F1-score (0.93) respecto a enfoques tradicionales, junto con una reducción superior al 50% en consumo energético.

**General Objective**: Desarrollar y validar una arquitectura de red híbrida satelital-terrestre para el monitoreo ambiental avanzado mediante la integración inteligente de datos de percepción remota e IoT.

**Specific Objectives**: 
- Diseñar un modelo de capas para la integración eficiente de datos satelitales y terrestres.
- Implementar mecanismos adaptativos de fusión multi-sensor en entornos edge-cloud.
- Evaluar el rendimiento del sistema en métricas de cobertura, latencia, precisión de detección y eficiencia energética.
- Analizar limitaciones, implicaciones prácticas y direcciones futuras para aplicaciones en misiones ambientales.

**Justification**: La creciente urgencia del monitoreo ambiental ante el cambio climático y eventos extremos exige soluciones que superen las limitaciones individuales de los sistemas satelitales (baja resolución temporal) y IoT terrestre (cobertura restringida). Esta investigación aporta una solución técnica innovadora que habilita toma de decisiones en tiempo útil, con alto impacto en gestión de desastres, conservación de ecosistemas y políticas ambientales, contribuyendo a la sostenibilidad global y al avance hacia redes 6G NTN-IoT.

**Methodology**: Se siguió un enfoque experimental mixto (simulación y prototipo físico). Se diseñó una arquitectura de cuatro capas, implementando fusión ponderada adaptativa y orquestación inteligente de conectividad. La validación se realizó mediante 50 iteraciones Monte Carlo en tres escenarios ambientales (bosque, costero, mixto), utilizando nodos Raspberry Pi, LoRaWAN, 5G NR y simulaciones NS-3 para enlaces NTN. Se emplearon métricas estandarizadas (RMSE, F1-score, consumo energético) y comparación contra baselines.

**Scope**: Desarrollo y validación experimental de arquitectura híbrida IoT-satelital para monitoreo ambiental en escenarios controlados y simulados (alcance: 120 nodos, 72 horas).

**Activities**: 
1. Revisión del estado del arte y definición de requisitos.
2. Diseño de la arquitectura de capas y mecanismos de fusión.
3. Implementación de prototipo y plataforma experimental.
4. Ejecución de pruebas y campañas de simulación/experimentación.
5. Análisis de resultados, discusión de limitaciones e identificación de trabajos futuros.

**Resources**: 
- Hardware: Nodos edge (Raspberry Pi 4/5), sensores ambientales, gateways LoRaWAN/5G.
- Software: NS-3 (simulación NTN), frameworks edge computing, algoritmos de ML ligeros (MobileNetV2 cuantizada).
- Datos: Fuentes satelitales simuladas (multi-espectrales) y lecturas IoT en tiempo real.

**Limitations**: Dependencia de modelos de canal NTN maduros, vulnerabilidades de seguridad en gateways híbridos, variabilidad extrema de condiciones ambientales, y requerimientos computacionales del procesamiento edge en nodos de bajo consumo.
```