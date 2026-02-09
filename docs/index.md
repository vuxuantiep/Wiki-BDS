# BDS Platform Control Center

Willkommen im zentralen Dokumentations‑ und Management‑Hub der BDS‑Plattform.  
Dieses Control‑Center vereint:

- Systemarchitektur  
- Scraping‑Pipelines  
- OSINT‑Module  
- LLM‑Pipelines  
- Content‑Engine  
- Monitoring  
- Security (Harbor, RBAC, MFA, Scanning)  
- n8n‑Automationen  
- API‑Dokumentation  

---

## 🧩 Systemarchitektur

Die BDS‑Plattform besteht aus zwei klar getrennten Knoten:

- **Harbor‑Node** (Security, Registry, RBAC, MFA, Scanning)
- **Runtime‑Node** (Mini‑PC: API, Scraping, Processing, DB, LLM, Content Engine)

### Interaktives Architekturdiagramm

<div>
  <!-- Dein interaktives SVG kommt hier rein -->
</div>

---

## 📚 Dokumentationsbereiche

### 🔧 Architektur
- [System Overview](architecture/overview.md)
- [Runtime Node](architecture/runtime-node.md)
- [Harbor Node](architecture/harbor-node.md)
- [LLM Pipeline](architecture/llm-pipeline.md)
- [Scraping Pipeline](architecture/scraping-pipeline.md)
- [Processing Pipeline](architecture/processing-pipeline.md)
- [Content Engine](architecture/content-engine.md)
- [OSINT Layer](architecture/osint-layer.md)

### 🤖 Workflows
- [Insight → Script → YouTube (n8n)](workflows/insight-to-youtube.md)
- [Content Publishing Pipeline](workflows/content-publishing.md)

### 📊 Monitoring
- [Grafana Dashboards](monitoring/grafana.md)
- [Uptime Kuma](monitoring/uptime-kuma.md)

### 🔐 Security
- [Harbor RBAC](security/harbor-rbac.md)
- [Harbor MFA](security/harbor-mfa.md)
- [Harbor Scanning](security/harbor-scanning.md)
- [Backup Strategy](security/backup-strategy.md)

### 🧠 LLM
- [Ollama Setup](llm/ollama.md)
- [Hybrid LLM Gateway](llm/hybrid-gateway.md)
- [Model Selection](llm/model-selection.md)

### 🧩 API
- [OpenAPI Docs](api/openapi.md)

---

## 🧭 Ziel dieses Control‑Centers

Dieses Wiki dient als:

- zentrale Wissensbasis  
- technische Dokumentation  
- Monitoring‑Cockpit  
- Content‑Engine‑Steuerzentrale  
- DevOps‑Playbook  
- Security‑Hub  

Alles an einem Ort.  
Alles versioniert.  
Alles CI/CD‑automatisiert.

---