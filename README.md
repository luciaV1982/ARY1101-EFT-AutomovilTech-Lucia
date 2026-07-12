# ARY1101 — Evaluación Final Transversal

## Automóvil Tech: Migración, Alta Disponibilidad y Gobierno Cloud en AWS

Proyecto individual desarrollado por **Lucía Villalobos** para la asignatura **Infraestructura Cloud II — ARY1101**.

---

## Descripción

Automóvil Tech es una empresa chilena dedicada a la venta de vehículos nuevos. Su plataforma actual funciona en un entorno on-premise con tecnologías obsoletas, baja disponibilidad, ausencia de monitoreo, respaldos limitados y altos costos operacionales.

Este proyecto propone la migración de la plataforma hacia Amazon Web Services mediante una arquitectura segura, escalable, monitoreada y altamente disponible.

La solución contempla la migración de una aplicación web de tres capas:

- Frontend: HTML, JavaScript y Nginx.
- Backend: Node.js y Express.
- Base de datos: MySQL sobre Amazon RDS.

---

## Objetivos

- Analizar técnica y económicamente la migración desde on-premise hacia AWS.
- Migrar imágenes Docker hacia Amazon ECR.
- Desplegar la aplicación en instancias Amazon EC2.
- Implementar Amazon RDS MySQL en modalidad Multi-AZ.
- Diseñar alta disponibilidad mediante Application Load Balancer y Auto Scaling Group.
- Configurar monitoreo con Amazon CloudWatch y alertas mediante Amazon SNS.
- Implementar respaldos, snapshots y pruebas de restauración.
- Analizar costos, rightsizing y oportunidades de optimización.
- Aplicar gobierno cloud mediante IAM, tags, CloudTrail, AWS CAF y Well-Architected Tool.

---

## Arquitectura objetivo

La arquitectura TO-BE considera los siguientes componentes:

- VPC `10.0.0.0/22`.
- Dos zonas de disponibilidad.
- Dos subredes públicas.
- Dos subredes privadas.
- Application Load Balancer.
- Auto Scaling Group:
  - mínimo: 2 instancias;
  - deseado: 2 instancias;
  - máximo: 4 instancias.
- EC2 Amazon Linux 2023.
- Docker y Docker Compose.
- Amazon ECR.
- Amazon RDS MySQL Multi-AZ.
- Cifrado EBS y RDS.
- CloudWatch Agent, dashboards, métricas, logs y alarmas.
- Amazon SNS.
- Backups de RDS, snapshots EBS y restore simulado.
- CloudTrail, tagging y Well-Architected Tool.

---

## Estructura del repositorio

```text
ARY1101-EFT-AutomovilTech-Lucia
├── app
│   ├── backend
│   ├── db
│   ├── frontend
│   ├── .env.example
│   └── docker-compose.yml
├── assets
│   ├── icons
│   └── logos
├── aws
│   ├── performance-tests
│   ├── scripts
│   └── userdata
├── docs
│   ├── diagramas
│   ├── evidencias
│   ├── informe
│   └── presentacion
├── referencias
├── sql
│   └── init.sql
├── .gitignore
├── CHANGELOG.md
├── LICENSE
└── README.md