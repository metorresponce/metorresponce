> Idiomas disponibles / Available languages: [*Español*](README.ES.md) / [*English*](README.md)

# Mariano Enrique Torres Ponce - Riesgo Tecnológico y Ciberseguridad Aplicada

Consultor en riesgo tecnológico y ciberseguridad aplicada, enfocado en el uso seguro de tecnología, el análisis de exposición digital, la confiabilidad operativa y la reducción del riesgo en entornos IT complejos.

Consultor Principal en Riskentis. [Riesgo Tecnológico](https://www.riesgotecnologico.com/) es la marca operativa de servicios de Riskentis.

Combino la práctica técnica en infraestructura cloud, operación de entornos productivos, automatización y observabilidad con la gestión del riesgo y el derecho informático para evaluar cómo se despliegan, exponen, monitorean, acceden y mantienen los sistemas.

**Perfil profesional y publicaciones:** [www.metorresponce.com](https://www.metorresponce.com/)  
**Riesgo Tecnológico:** [www.riesgotecnologico.com](https://www.riesgotecnologico.com/)

## Trabajo técnico seleccionado

Demostraciones técnicas reproducibles e independientes, pensadas para su revisión local y validación mediante GitHub Actions. Ilustran cómo la infraestructura, la automatización, el monitoreo y los controles operativos contribuyen al análisis del riesgo y a la preparación ante incidentes.

### Ciberseguridad aplicada y riesgo tecnológico

- **[Digital Exposure Audit](https://github.com/metorresponce/digital-exposure-audit)** — Comprobaciones no intrusivas sobre un hostname público autorizado: DNS, redirecciones HTTP, verificación TLS y observaciones contextualizadas de cabeceras de seguridad. Genera registros de evidencia en JSON y Markdown con manifiesto de integridad SHA-256. [Workflow de pruebas](https://github.com/metorresponce/digital-exposure-audit/actions/workflows/ci.yml)

### Infraestructura como código

- **[Terraform Local Demo](https://github.com/metorresponce/terraform-local-demo/blob/main/README.md)** — Infraestructura reproducible sin proveedores cloud (`local` + `random`); validación con `fmt` y `validate`. [Workflow de CI](https://github.com/metorresponce/terraform-local-demo/actions/workflows/terraform-ci.yml)
- **[AWS Serverless Local Demo](https://github.com/metorresponce/aws-serverless-local-demo/blob/main/README.md)** — Laboratorio serverless sobre LocalStack con S3, SQS y DynamoDB, orientado a pruebas de integración reproducibles y validación de bajo costo. [Workflow de CI](https://github.com/metorresponce/aws-serverless-local-demo/actions/workflows/ci.yml)

### Kubernetes y control operativo

- **[Kubernetes Admin Ops Kit](https://github.com/metorresponce/k8s-admin-ops-kit/blob/main/README.md)** — Runbooks-as-code con playbooks de Ansible para cordon/drain, reinicios ordenados, rollback y validación en CI con KinD. Incluye probes, PDB y NetworkPolicy. [Workflow de CI](https://github.com/metorresponce/k8s-admin-ops-kit/actions/workflows/ci.yml)

### Observabilidad y confiabilidad

- **[FastAPI Observability Demo](https://github.com/metorresponce/fastapi-observability-demo/blob/main/README.md)** — Servicio FastAPI que expone `/metrics`, con pruebas de instrumentación, monitoreo y validación orientada a la confiabilidad. [Workflow de pruebas](https://github.com/metorresponce/fastapi-observability-demo/actions/workflows/ci.yml)
- **[GitHub Observability Demo](https://github.com/metorresponce/github-observability-demo/blob/main/README.md)** — Stack de Prometheus + Grafana con recolección de métricas de GitHub mediante exporter, orientado a dashboards y experimentos de monitoreo. [Validación de Compose](https://github.com/metorresponce/github-observability-demo/actions/workflows/compose-validate.yml)

## Investigación académica y divulgación

- **[Archivo de investigación académica (academic-impact)](https://github.com/metorresponce/academic-impact)** — Publicaciones académicas, versiones de acceso abierto, evidencia documental de citas y materiales complementarios, con énfasis en la preservación y la trazabilidad académica.
- **[Mariano Torres Ponce | Derecho y Ciberseguridad](https://www.youtube.com/@metorresponce)** — Divulgación en español sobre riesgo tecnológico, exposición digital, fraude online, adopción segura de inteligencia artificial y ciberseguridad aplicada.

## Áreas de enfoque

- Ciberseguridad aplicada, análisis de exposición digital y uso seguro de tecnología.
- Riesgo de IA, políticas de uso seguro, impacto regulatorio y derecho informático.
- Revisión de infraestructura cloud, controles orientados a producción y entornos críticos.
- Confiabilidad operativa, observabilidad, trazabilidad, preparación ante incidentes y continuidad.
- Automatización, validación técnica reproducible y traducción de hallazgos técnicos en decisiones de negocio, legales y operativas.
