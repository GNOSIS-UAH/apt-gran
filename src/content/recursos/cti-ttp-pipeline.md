---
titulo: "APT-GRAN CTI TTP extraction pipeline"
tipo: software
resumen: "Pipeline que extrae técnicas de MITRE ATT&CK Enterprise v15.1 de informes CTI en PDF con la API de Claude, comprueba cada fragmento citado contra el texto del informe, envía lo dudoso a una cola de revisión humana por estratos y guarda los resultados en JSON y STIX 2.1. Aplicado al dataset del proyecto, ha extraído 29.110 técnicas de 1.470 informes con una precisión medida en producción de 0,95 [0,92–0,97]. Incluye el banco de evaluación, el documento de diseño y la CLI `cti`."
resumen_en: "Pipeline that extracts MITRE ATT&CK Enterprise v15.1 techniques from PDF CTI reports with the Claude API, checks every quoted passage against the report text, sends doubtful cases to a stratified human review queue and stores the results as JSON and STIX 2.1. Run on the project dataset, it extracted 29,110 techniques from 1,470 reports with a measured production precision of 0.95 [0.92–0.97]. It ships with the evaluation bench, the design document and the `cti` CLI."
privado: true
github: "https://github.com/GNOSIS-UAH/cti-ttp-pipeline"
cita: "de la Hoz, E. (2026). APT-GRAN CTI TTP extraction pipeline. Universidad de Alcalá."
---
