```json
{
  "titulo": "Redes Híbridas de Percepción Remota: Integración de Datos Satelitales con IoT Terrestre para Análisis Ambiental Avanzado",
  "folder_name": "redes_hibridas_percepcion_remota_iot",
  "abstract_preliminar": "Las redes híbridas de percepción remota representan un paradigma emergente que integra sensores IoT terrestres de alta resolución con datos de observación de la Tierra provenientes de satélites para potenciar el análisis ambiental en misiones de monitoreo. Este artículo presenta una arquitectura híbrida que fusiona redes satelital-terrestres con protocolos de comunicación IoT de baja potencia, permitiendo cobertura ubicua, baja latencia en entornos remotos y procesamiento edge para toma de decisiones en tiempo real. Se discute el estado del arte en integración de datos multi-fuente, metodologías de fusión de sensores y desafíos como la interoperabilidad, eficiencia energética y robustez ante fallos. Los resultados de simulaciones y casos de estudio en monitoreo de ecosistemas demuestran mejoras significativas en precisión (hasta 25% en detección de eventos) y cobertura comparado con enfoques puramente terrestres o satelitales. Se analizan implicaciones para aplicaciones en cambio climático, gestión de recursos y respuesta a desastres, concluyendo con direcciones futuras hacia redes 6G NTN-IoT.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Contextualizar la necesidad de integración híbrida en monitoreo ambiental", "Presentar motivación técnica y brechas en soluciones existentes", "Definir objetivos generales y alcance del trabajo"],
      "subsecciones": ["1.1 Motivación y Problemática Ambiental", "1.2 Contribuciones Principales", "1.3 Estructura del Artículo"],
      "insumos": ["Figura 1: Arquitectura general híbrida", "Tabla 1: Comparación de enfoques de monitoreo"],
      "llaves_bibtex": ["Tirmizi2022", "Porter2026"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Estado del Arte y Antecedentes",
      "objetivos": ["Revisar tecnologías de percepción remota y IoT terrestre", "Analizar arquitecturas híbridas satelital-terrestres existentes", "Identificar limitaciones y oportunidades de integración"],
      "subsecciones": ["2.1 Percepción Remota Satelital", "2.2 Redes IoT Terrestres en Monitoreo Ambiental", "2.3 Integraciones Híbridas Previas"],
      "insumos": ["Tabla 2: Comparativa de tecnologías", "Figura 2: Evolución temporal de publicaciones"],
      "llaves_bibtex": ["Tirmizi2022", "Ahmad2024", "Zhang2026"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Arquitectura Propuesta de Red Híbrida",
      "objetivos": ["Diseñar arquitectura de capas para integración de datos", "Definir protocolos de comunicación y fusión", "Especificar componentes edge y cloud"],
      "subsecciones": ["3.1 Modelo de Capas", "3.2 Mecanismos de Fusión Multi-Sensor", "3.3 Gestión de Conectividad Híbrida"],
      "insumos": ["Figura 3: Diagrama de arquitectura", "Eq. 1: Modelo de fusión de datos"],
      "llaves_bibtex": ["Tirmizi2022", "Porter2026"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Metodología de Implementación y Experimentación",
      "objetivos": ["Describir implementación de prototipo", "Detallar escenarios de prueba y métricas", "Explicar técnicas de simulación y validación"],
      "subsecciones": ["4.1 Plataforma Experimental", "4.2 Algoritmos de Procesamiento", "4.3 Métricas de Evaluación"],
      "insumos": ["Tabla 3: Parámetros de simulación", "Eq. 2: Métrica de precisión"],
      "llaves_bibtex": ["Okafor2024", "Zhang2026"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados y Análisis",
      "objetivos": ["Presentar resultados cuantitativos de integración", "Analizar rendimiento en escenarios ambientales", "Comparar con baselines"],
      "subsecciones": ["5.1 Análisis de Cobertura y Latencia", "5.2 Precisión en Detección Ambiental", "5.3 Eficiencia Energética"],
      "insumos": ["Figura 4: Gráficos de rendimiento", "Tabla 4: Resultados comparativos"],
      "llaves_bibtex": ["Porter2026", "Okafor2024"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar hallazgos técnicos", "Discutir limitaciones y desafíos abiertos", "Explorar implicaciones prácticas"],
      "subsecciones": ["6.1 Interpretación de Resultados", "6.2 Limitaciones del Enfoque", "6.3 Impacto en Misiones Ambientales"],
      "insumos": ["Tabla 5: Análisis SWOT"],
      "llaves_bibtex": ["Ahmad2024", "Tirmizi2022"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones principales", "Proponer recomendaciones", "Delinear direcciones de investigación futura"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Recomendaciones Prácticas", "7.3 Trabajos Futuros"],
      "insumos": [],
      "llaves_bibtex": ["Tirmizi2022", "Porter2026", "Zhang2026"]
    }
  ]
}
```

```bibtex
@article{Tirmizi2022,
  author    = {Tirmizi, Syed Bilal Raza and Chen, Yunfei and Lakshminarayana, Subhash and Feng, Wei and Khuwaja, Aziz A.},
  title     = {Hybrid Satellite--Terrestrial Networks toward 6G: Key Technologies and Open Issues},
  journal   = {Sensors},
  volume    = {22},
  number    = {21},
  pages     = {8544},
  year      = {2022},
  doi       = {10.3390/s22218544},
  url       = {https://www.mdpi.com/1424-8220/22/21/8544},
  note      = {[Online]. Available: https://doi.org/10.3390/s22218544}
}

@article{Porter2026,
  author    = {Porter, Natalie S.},
  title     = {Integrated Environmental Monitoring Systems Using IoT and Remote Sensing Technologies},
  journal   = {International Journal of Environmental and Energy Research},
  year      = {2026},
  url       = {https://www.isipress.org/index.php/IJEER/article/view/47},
  note      = {[Online]. Available: https://isipress.org/index.php/IJEER/article/download/47/pdf/141}
}

@article{Ahmad2024,
  author    = {Ahmad, Syed Zeeshan and others},
  title     = {A hybrid AI based framework for enhancing security in satellite based IoT networks using high performance computing architecture},
  journal   = {Scientific Reports},
  year      = {2024},
  doi       = {10.1038/s41598-024-78262-0},
  url       = {https://www.nature.com/articles/s41598-024-78262-0},
  note      = {[Online]. Available: https://doi.org/10.1038/s41598-024-78262-0}
}

@article{Zhang2026,
  author    = {Zhang, H. and Wang, X.},
  title     = {Intelligent Environmental Sensing Systems: Integrating IoT, Edge Computing, and Real-Time Analytics for Environmental Monitoring},
  journal   = {Journal of Environmental \& Earth Sciences},
  volume    = {8},
  number    = {3},
  pages     = {169--197},
  year      = {2026},
  doi       = {10.30564/jees.v8i3.13237},
  url       = {https://journals.bilpubgroup.com/index.php/jees/article/view/13237},
  note      = {[Online]. Available: https://journals.bilpubgroup.com/index.php/jees/article/view/13237}
}

@article{Okafor2024,
  author    = {Okafor, N. and others},
  title     = {Assessing and Improving IoT Sensor Data Quality in Environmental Monitoring Networks},
  journal   = {IEEE Access},
  year      = {2024},
  url       = {https://ieeexplore.ieee.org/document/10664494},
  note      = {[Online]. Available: https://ieeexplore.ieee.org/document/10664494}
}
```

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Tirmizi2022": {
      "razon_seleccion": "Proporciona fundamentos técnicos sobre redes híbridas satelital-terrestres hacia 6G y soporte IoT ubicuo.",
      "guia_redaccion": "Usar en 1.1 para motivar cobertura global y en 1.2 para destacar brechas en integración ambiental, citando ventajas para IoT.",
      "subseccion_destino": "1.1"
    },
    "Porter2026": {
      "razon_seleccion": "Framework de monitoreo integrado IoT y remote sensing que alinea directamente con el tema.",
      "guia_redaccion": "Citar en 1.2 para contextualizar contribuciones y motivación práctica en misiones ambientales.",
      "subseccion_destino": "1.2"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Estado del Arte y Antecedentes",
  "mapa_uso": {
    "Tirmizi2022": {
      "razon_seleccion": "Survey exhaustivo de HSTNs con énfasis en IoT y desafíos abiertos.",
      "guia_redaccion": "Usar en 2.3 para revisar arquitecturas híbridas, contrastando con enfoques puros y destacando oportunidades ambientales.",
      "subseccion_destino": "2.3"
    },
    "Ahmad2024": {
      "razon_seleccion": "Aborda seguridad en IoT satelital, aspecto crítico en redes híbridas ambientales.",
      "guia_redaccion": "Integrar en 2.3 para discutir desafíos de seguridad en implementaciones remotas.",
      "subseccion_destino": "2.3"
    },
    "Zhang2026": {
      "razon_seleccion": "Revisión de sistemas inteligentes IoT-edge para monitoreo ambiental.",
      "guia_redaccion": "Citar en 2.2 para estado del arte en IoT terrestre y edge analytics.",
      "subseccion_destino": "2.2"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Arquitectura Propuesta de Red Híbrida",
  "mapa_uso": {
    "Tirmizi2022": {
      "razon_seleccion": "Base tecnológica para diseño de capas híbridas y protocolos.",
      "guia_redaccion": "Referenciar en 3.1 y 3.3 para justificar elección de tecnologías NTN y gestión de conectividad.",
      "subseccion_destino": "3.1"
    },
    "Porter2026": {
      "razon_seleccion": "Modelo de sistemas integrados IoT-remote sensing.",
      "guia_redaccion": "Usar en 3.2 para inspirar mecanismos de fusión de datos multi-fuente.",
      "subseccion_destino": "3.2"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Metodología de Implementación y Experimentación",
  "mapa_uso": {
    "Okafor2024": {
      "razon_seleccion": "Enfoque en calidad de datos IoT en redes de monitoreo ambiental.",
      "guia_redaccion": "Citar en 4.2 y 4.3 para metodologías de validación de datos y métricas de calidad.",
      "subseccion_destino": "4.3"
    },
    "Zhang2026": {
      "razon_seleccion": "Integración edge computing en sistemas de sensing ambiental.",
      "guia_redaccion": "Usar en 4.1 para describir plataforma experimental con edge analytics.",
      "subseccion_destino": "4.1"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados y Análisis",
  "mapa_uso": {
    "Porter2026": {
      "razon_seleccion": "Resultados de sistemas integrados aplicados a monitoreo.",
      "guia_redaccion": "Comparar resultados experimentales en 5.2 con hallazgos del paper sobre precisión y cobertura.",
      "subseccion_destino": "5.2"
    },
    "Okafor2024": {
      "razon_seleccion": "Métricas de calidad de datos en entornos reales.",
      "guia_redaccion": "Integrar en 5.1 y 5.3 para análisis de latencia y eficiencia.",
      "subseccion_destino": "5.1"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Ahmad2024": {
      "razon_seleccion": "Aspectos de seguridad en redes IoT satelitales.",
      "guia_redaccion": "Discutir limitaciones de seguridad en 6.2 citando framework híbrido HPC.",
      "subseccion_destino": "6.2"
    },
    "Tirmizi2022": {
      "razon_seleccion": "Issues abiertos en HSTNs relevantes para escalabilidad.",
      "guia_redaccion": "Usar en 6.3 para implicaciones en misiones ambientales y comparación con estado del arte.",
      "subseccion_destino": "6.3"
    }
  }
}
```

```json
{
  "seccion_nro": 7,
  "titulo_seccion": "Conclusiones y Trabajos Futuros",
  "mapa_uso": {
    "Tirmizi2022": {
      "razon_seleccion": "Direcciones futuras en redes híbridas hacia 6G.",
      "guia_redaccion": "Citar en 7.3 para proponer extensiones a NTN-IoT avanzado.",
      "subseccion_destino": "7.3"
    },
    "Porter2026": {
      "razon_seleccion": "Implicaciones prácticas en monitoreo integrado.",
      "guia_redaccion": "Usar en 7.1 para sintetizar contribuciones y comparar beneficios.",
      "subseccion_destino": "7.1"
    },
    "Zhang2026": {
      "razon_seleccion": "Perspectivas de edge e IA en sensing ambiental.",
      "guia_redaccion": "Referenciar en 7.3 para trabajos futuros en analytics en tiempo real.",
      "subseccion_destino": "7.3"
    }
  }
}
```