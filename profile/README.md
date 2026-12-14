# Faraday STEM

Ecosistema de infraestructura, plataforma y desarrollo bajo el dominio **`faraday.org.mx`**.

---

## 🧭 Convención de Nomenclatura (Taxonomía)

Para mantener claridad visual entre la capa física/operativa y el desarrollo de software, utilizamos dos universos conceptuales:

1. **Mitología Griega** $\rightarrow$ **Infraestructura, Redes y Cómputo:** Los cimientos que sostienen, conectan y protegen el ecosistema (*hostnames*, subdominios internos y repositorios de IaC/GitOps).
2. **Científicos y Filósofos** $\rightarrow$ **Software, Servicios y R&D:** La capa de lógica, datos, inteligencia y productos desarrollados sobre la plataforma.

---

## 🏛️ Capa 1: Infraestructura y Operaciones (Mitología Griega)

| Componente | Nombre / Hostname | Subdominio (`faraday.org.mx`) | Repositorio | Rol Técnico |
| :--- | :--- | :--- | :--- | :--- |
| **Hipervisores (PVE)** | `hyperion-01` .. `hyperion-05` | `hyperion-##.faraday.org.mx` | `FaradaySTEM/hyperion` | Clúster de 5 nodos Proxmox VE (*bare-metal* y virtualización). |
| **Kubernetes On-Prem** | `talos-01` .. `talos-03` | `talos-##.faraday.org.mx` | `FaradaySTEM/talos` | Nodos VMs corriendo Talos Linux OS y cargas K8s. |
| **Firewall / Perímetro** | `charon` | `charon.faraday.org.mx` | `FaradaySTEM/charon` | Filtrado de tráfico, reglas de frontera y enrutamiento. |
| **Gestión de Secretos** | `erebus` | `erebus.faraday.org.mx` | `FaradaySTEM/erebus` | HashiCorp Vault, llaves, tokens y credenciales cifradas. |
| **Enlace Híbrido** | `iris` | `iris.faraday.org.mx` | `FaradaySTEM/iris` | Conectividad y túneles seguros entre *on-prem* y *cloud*. |
| **Observabilidad** | `argus` | `argus.faraday.org.mx` | `FaradaySTEM/argus` | Métricas, logs, trazas, *dashboards* y alertas (equivalente a Heimdall). |
| **CI/CD & Runners** | `hephaestus` / `myrmidon-##` | `hephaestus.faraday.org.mx` | `FaradaySTEM/hephaestus` | *Workflows* de GitHub Actions y *self-hosted runners* locales. |

---

## 🔬 Capa 2: Repositorios, Servicios y Plataforma (Científicos y Filósofos)

| Repositorio | Subdominio Sugerido | Inspiración | Rol Técnico |
| :--- | :--- | :--- | :--- |
| **`FaradaySTEM/maxwell`** | `maxwell.faraday.org.mx` / `api.faraday.org.mx` | James Clerk Maxwell | *API Gateway*, *service mesh* y enrutamiento inteligente. |
| **`FaradaySTEM/hypatia`** | `hypatia.faraday.org.mx` | Hipatia de Alejandría | Analítica, ciencia de datos e indexación de conocimiento. |
| **`FaradaySTEM/democritus`** | `core.faraday.org.mx` | Demócrito | Microservicios atómicos, librerías compartidas y contenedores base. |
| **`FaradaySTEM/lucretius`** | `docs.faraday.org.mx` / `events.faraday.org.mx` | Tito Lucrecio Caro | Documentación central (*De rerum natura*) y *event streaming*. |
| **`FaradaySTEM/epicurus`** | `portal.faraday.org.mx` / `status.faraday.org.mx` | Epicuro | Orquestación, *self-healing* y experiencia de usuario. |
| **`FaradaySTEM/darwin`** | `darwin.faraday.org.mx` | Charles Darwin | Modelos de IA/ML, entrenamiento y experimentación continua. |
| **`FaradaySTEM/oppenheimer`** | `compute.faraday.org.mx` | J. Robert Oppenheimer | Cómputo de alto rendimiento (HPC) y *sandboxes* / *harness* de agentes. |

---

## 📋 Gestión de Trabajo (GitHub Projects)

* **Flujo:** Kanban unificado a nivel de organización (`Backlog` $\rightarrow$ `Ready` $\rightarrow$ `In Progress` $\rightarrow$ `In Review` $\rightarrow$ `Done`).
* **Vistas principales:**
  * **Infraestructura:** Filtrada por repositorios mitológicos (`hyperion`, `talos`, `charon`, `erebus`, `iris`, `argus`, `hephaestus`).
  * **Plataforma & R&D:** Filtrada por repositorios de científicos y filósofos.
