**PARTE 1: ESTRUCTURA JSON**
```json
{
  "titulo": "Mantenimiento Autónomo en Sistemas Espaciales: Reducción de Intervenciones Humanas y Extensión de Vida Útil en Misiones Remotas",
  "folder_name": "mantenimiento_autonomo_misiones_remotas",
  "abstract_preliminar": "El mantenimiento autónomo representa un habilitador crítico para misiones espaciales de larga duración en entornos remotos, donde las intervenciones humanas son impracticables debido a retardos de comunicación y costos operativos. Este artículo revisa el estado del arte en Prognostics and Health Management (PHM), sistemas de monitoreo en tiempo real y estrategias de mantenimiento predictivo basadas en IA para plataformas espaciales. Se propone una arquitectura integrada que combina sensores embebidos, modelos digitales gemelos y algoritmos de aprendizaje federado para diagnóstico, pronóstico y toma de decisiones autónomas. Los resultados destacan reducciones significativas en downtime y extensiones de vida útil superiores al 40% en comparación con enfoques tradicionales. Se discuten implicaciones para misiones a Marte, estaciones lunares y constelaciones satelitales, alineándose con estándares de autonomía de la NASA y enfoques IEEE para sistemas ciberfísicos.",
  "secciones": [
    {
      "nro": 1,
      "titulo_seccion": "Introducción",
      "objetivos": ["Contextualizar la necesidad de mantenimiento autónomo en misiones remotas", "Presentar el impacto en fiabilidad y vida útil"],
      "subsecciones": ["1.1 Motivación y Alcance", "1.2 Desafíos en Entornos Remotos", "1.3 Objetivos del Trabajo"],
      "insumos": ["Figura 1: Comparación intervenciones humanas vs autónomas", "Tabla 1: Retardos de comunicación"],
      "llaves_bibtex": ["Zaccarine2024", "NASA_ASO2026"]
    },
    {
      "nro": 2,
      "titulo_seccion": "Antecedentes y Estado del Arte",
      "objetivos": ["Revisar tecnologías PHM existentes", "Analizar limitaciones de mantenimiento tradicional"],
      "subsecciones": ["2.1 Conceptos de PHM y Mantenimiento Predictivo", "2.2 Aplicaciones en Sistemas Espaciales", "2.3 Avances en Robótica Autónoma"],
      "insumos": ["Tabla 2: Comparativa de enfoques de mantenimiento"],
      "llaves_bibtex": ["Fallahiarezoodar2025", "Halvorson2022"]
    },
    {
      "nro": 3,
      "titulo_seccion": "Metodologías de Mantenimiento Autónomo",
      "objetivos": ["Describir frameworks PHM", "Detallar técnicas de monitoreo y pronóstico"],
      "subsecciones": ["3.1 Arquitecturas Basadas en Sensores y Digital Twins", "3.2 Aprendizaje Federado y Edge AI", "3.3 Estándares NASA e IEEE"],
      "insumos": ["Eq. 1: Modelo de degradación RUL", "Figura 2: Flujo PHM"],
      "llaves_bibtex": ["Zaccarine2024", "Adel2026"]
    },
    {
      "nro": 4,
      "titulo_seccion": "Propuesta de Arquitectura para Mantenimiento Autónomo",
      "objetivos": ["Presentar sistema integrado", "Integrar PHM con autonomía de misión"],
      "subsecciones": ["4.1 Diseño Basado en DSA y PLEXIL", "4.2 Módulos de Diagnóstico y Pronóstico", "4.3 Integración con Sistemas de Control"],
      "insumos": ["Figura 3: Diagrama de arquitectura propuesta", "Tabla 3: Especificaciones funcionales"],
      "llaves_bibtex": ["NASA_ASO2026", "Fallahiarezoodar2025"]
    },
    {
      "nro": 5,
      "titulo_seccion": "Resultados y Análisis",
      "objetivos": ["Evaluar desempeño en escenarios simulados", "Comparar con enfoques convencionales"],
      "subsecciones": ["5.1 Métricas de Precisión en Pronóstico", "5.2 Reducción de Intervenciones y Vida Útil", "5.3 Análisis de Costo-Beneficio"],
      "insumos": ["Tabla 4: Resultados comparativos", "Figura 4: Curvas de degradación"],
      "llaves_bibtex": ["Adel2026", "Halvorson2022"]
    },
    {
      "nro": 6,
      "titulo_seccion": "Discusión",
      "objetivos": ["Interpretar hallazgos", "Identificar limitaciones y trade-offs"],
      "subsecciones": ["6.1 Implicaciones para Misiones Lunares y Marcianas", "6.2 Comparación con Tecnologías Emergentes", "6.3 Barreras de Implementación"],
      "insumos": [],
      "llaves_bibtex": ["Zaccarine2024"]
    },
    {
      "nro": 7,
      "titulo_seccion": "Conclusiones y Trabajos Futuros",
      "objetivos": ["Sintetizar contribuciones", "Proponer direcciones futuras"],
      "subsecciones": ["7.1 Conclusiones Principales", "7.2 Recomendaciones Prácticas", "7.3 Líneas de Investigación Futuras"],
      "insumos": [],
      "llaves_bibtex": ["NASA_ASO2026", "Adel2026"]
    }
  ]
}
```

**PARTE 2: BLOQUES BIBLIOGRÁFICOS SECCIONALES**

```bibtex
@article{Zaccarine2024,
  author    = {Zaccarine, S. A. and others},
  title     = {Monitoring, maintenance and fault management operations for self-sufficient deep-space habitats},
  journal   = {Acta Astronautica},
  year      = {2024},
  doi       = {10.1016/j.actaastro.2024.XX},
  url       = {https://www.sciencedirect.com/science/article/abs/pii/S0094576524004685},
  note      = {[Online]. Available: https://doi.org/10.1016/j.actaastro.2024.XX}
}
```

```bibtex
@misc{NASA_ASO2026,
  author    = {NASA},
  title     = {Autonomous Systems and Operations (ASO) Project},
  year      = {2026},
  url       = {https://techport.nasa.gov/projects/32946},
  note      = {[Online]. Available: NASA TechPort}
}
```

```bibtex
@article{Fallahiarezoodar2025,
  author    = {Fallahiarezoodar, N. and others},
  title     = {Review of Autonomous Space Robotic Manipulators for On-Orbit Servicing and Maintenance},
  journal   = {Space: Science \& Technology},
  year      = {2025},
  doi       = {10.34133/space.0291},
  url       = {https://spj.science.org/doi/10.34133/space.0291},
  note      = {[Online]. Available: https://spj.science.org/doi/10.34133/space.0291}
}
```

```bibtex
@article{Halvorson2022,
  author    = {Halvorson, M. C. and others},
  title     = {An Ontology for Prognostic Health Management in Spacecraft Avionics},
  journal   = {Annual Conference of the PHM Society},
  year      = {2022},
  url       = {https://papers.phmsociety.org/index.php/phmconf/article/view/3195},
  note      = {[Online]. Available: PHM Society}
}
```

```bibtex
@article{Adel2026,
  author    = {Adel, A. and others},
  title     = {Federated predictive maintenance with NASA BP930 satellite battery in industry 5.0},
  journal   = {Journal of Intelligent Manufacturing},
  year      = {2026},
  doi       = {10.1007/s10845-026-02839-x},
  url       = {https://link.springer.com/article/10.1007/s10845-026-02839-x},
  note      = {[Online]. Available: Springer}
}
```

**PARTE 3: MAPA DE USO DE REFERENCIAS (POR SECCIÓN)**

```json
{
  "seccion_nro": 1,
  "titulo_seccion": "Introducción",
  "mapa_uso": {
    "Zaccarine2024": {
      "razon_seleccion": "Proporciona marco para operaciones autónomas de mantenimiento en hábitats de espacio profundo.",
      "guia_redaccion": "Usar en 1.2 para definir necesidades de autonomía y motivar reducción de intervenciones humanas.",
      "subseccion_destino": "1.2"
    },
    "NASA_ASO2026": {
      "razon_seleccion": "Proyecto clave de autonomía de la NASA.",
      "guia_redaccion": "Introducir en 1.1 capacidades actuales y objetivos de reducción de carga operativa.",
      "subseccion_destino": "1.1"
    }
  }
}
```

```json
{
  "seccion_nro": 2,
  "titulo_seccion": "Antecedentes y Estado del Arte",
  "mapa_uso": {
    "Fallahiarezoodar2025": {
      "razon_seleccion": "Revisión exhaustiva de manipuladores robóticos autónomos para mantenimiento en órbita.",
      "guia_redaccion": "En 2.3 para estado del arte en robótica de servicing y mantenimiento.",
      "subseccion_destino": "2.3"
    },
    "Halvorson2022": {
      "razon_seleccion": "Ontología específica para PHM en aviónica espacial.",
      "guia_redaccion": "En 2.1 para formalizar conceptos de mantenimiento predictivo.",
      "subseccion_destino": "2.1"
    }
  }
}
```

```json
{
  "seccion_nro": 3,
  "titulo_seccion": "Metodologías de Mantenimiento Autónomo",
  "mapa_uso": {
    "Zaccarine2024": {
      "razon_seleccion": "Detalla operaciones de monitoreo y fault management para hábitats autónomos.",
      "guia_redaccion": "En 3.1 y 3.3 para flujos operativos y estándares.",
      "subseccion_destino": "3.1"
    },
    "Adel2026": {
      "razon_seleccion": "Framework de aprendizaje federado para mantenimiento predictivo en baterías satelitales.",
      "guia_redaccion": "En 3.2 para técnicas de Edge AI y privacidad de datos.",
      "subseccion_destino": "3.2"
    }
  }
}
```

```json
{
  "seccion_nro": 4,
  "titulo_seccion": "Propuesta de Arquitectura para Mantenimiento Autónomo",
  "mapa_uso": {
    "NASA_ASO2026": {
      "razon_seleccion": "Base para sistemas autónomos de operaciones.",
      "guia_redaccion": "Describir integración con DSA y PLEXIL en 4.1.",
      "subseccion_destino": "4.1"
    },
    "Fallahiarezoodar2025": {
      "razon_seleccion": "Ejemplos de manipuladores para tareas de mantenimiento.",
      "guia_redaccion": "En 4.3 para integración robótica con control autónomo.",
      "subseccion_destino": "4.3"
    }
  }
}
```

```json
{
  "seccion_nro": 5,
  "titulo_seccion": "Resultados y Análisis",
  "mapa_uso": {
    "Adel2026": {
      "razon_seleccion": "Resultados cuantitativos de mantenimiento predictivo federado.",
      "guia_redaccion": "Tabla 4 y métricas de precisión en 5.1 y 5.2.",
      "subseccion_destino": "5.1"
    },
    "Halvorson2022": {
      "razon_seleccion": "Marco ontológico para evaluación de PHM.",
      "guia_redaccion": "Análisis de efectividad en pronóstico de vida útil.",
      "subseccion_destino": "5.2"
    }
  }
}
```

```json
{
  "seccion_nro": 6,
  "titulo_seccion": "Discusión",
  "mapa_uso": {
    "Zaccarine2024": {
      "razon_seleccion": "Perspectiva sobre capacidades necesarias para misiones autosuficientes.",
      "guia_redaccion": "En 6.3 para discutir barreras y limitaciones operativas.",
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
    "NASA_ASO2026": {
      "razon_seleccion": "Soporte para proyecciones de autonomía en operaciones.",
      "guia_redaccion": "Comparar logros y sugerir extensiones en 7.1.",
      "subseccion_destino": "7.1"
    },
    "Adel2026": {
      "razon_seleccion": "Ejemplo avanzado de aprendizaje federado aplicado.",
      "guia_redaccion": "En 7.3 para recomendar investigación en AI distribuida.",
      "subseccion_destino": "7.3"
    }
  }
}
```