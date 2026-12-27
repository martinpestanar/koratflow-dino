# ❄️ Korat Flow Dino — Simulador Termodinámico, HMI & Servidor MCP

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)](https://python.org)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com)
[![MCP](https://img.shields.io/badge/MCP-Server-6E56CF)]()
[![CoolProp](https://img.shields.io/badge/Thermo-CoolProp-0F766E)]()

Prototipo de **simulación térmica y monitoreo operativo** para sistemas de refrigeración de alta densidad, combinando cálculos termodinámicos reales con **CoolProp**, un **dashboard HMI**, validación de integridad de parámetros y un **servidor MCP** contenedorizado con **Docker**.

---

## 🎯 Enfoque Técnico

Este proyecto une mi formación previa en **refrigeración industrial y automatización PLC** con herramientas modernas de software e IA:
- **Rigor físico:** cálculos termodinámicos respaldados por `CoolProp` en lugar de heurísticas arbitrarias.
- **Validación de integridad:** reglas de control de parámetros y rangos seguros (`validador_integridad.py`).
- **Interfaz operativa:** tablero HMI (`hmi_dashboard.py`) para supervisión visual de variables.
- **Exposición para agentes IA:** servidor MCP (`mcp_server.py`) listo para integración con clientes compatibles.

---

## 📂 Componentes Principales

| Archivo | Descripción |
| :--- | :--- |
| `thermal_simulator.py` / `simulador_termico_v2.py` | Motores de simulación térmica |
| `validador_integridad.py` | Validación de rangos y consistencia de telemetría |
| `hmi_dashboard.py` | Dashboard de visualización HMI |
| `mcp_server.py` | Servidor MCP (Model Context Protocol) |
| `test_coolprop.py` | Pruebas de cálculo termodinámico con CoolProp |
| `Dockerfile` / `docker-compose.yml` | Empaquetado y despliegue reproducible |
| `agent_base.md` / `skills.md` | Definición operativa del agente y principios de seguridad |

---

## 🚀 Ejecución con Docker

```bash
git clone https://github.com/martinpestanar/koratflow-dino.git
cd koratflow-dino
docker-compose up --build
```

O en entorno local de Python:

```bash
pip install -r requirements.txt
python test_coolprop.py
```

---

## 👤 Autor

**Martín Pestana** — *CRM, MarTech & AI Automation Specialist*  
[LinkedIn](https://www.linkedin.com/in/martinpestanar) · [GitHub](https://github.com/martinpestanar) · [Email](mailto:martinenrique.pe@gmail.com)
