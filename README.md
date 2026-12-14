<div align="center">
  <h1>Cássio Rodrigo Soares do Prado</h1>
  <h3>Senior .NET Software Engineer &amp; Solutions Architect</h3>
  <p>
    <strong>C# &bull; .NET (Framework to .NET 10) &bull; Clean Architecture &amp; CQRS &bull; SQL Server, Oracle &amp; PostgreSQL Tuning &bull; Rust, Python &amp; Applied AI</strong>
  </p>

  <p>
    <a href="https://www.linkedin.com/in/cassiorsp" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-cassiorsp-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
    </a>
    <a href="mailto:cassiorsp@gmail.com">
      <img src="https://img.shields.io/badge/Email-cassiorsp%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
    </a>
    <a href="https://www.linkedin.com/in/cassiorsp" target="_blank">
      <img src="https://img.shields.io/badge/Status-Open_to_Remote_(BR_%26_LATAM)-10B981?style=for-the-badge" alt="Open to Remote Opportunities" />
    </a>
  </p>
</div>

---

### 🎯 Resumo Executivo

Engenheiro e Arquiteto de Software com **21+ anos de trajetória em Tecnologia da Informação** e **11+ anos focados em engenharia de software corporativo de missão crítica** no ecossistema Microsoft (**C#, ASP.NET Core, .NET 10, Blazor, .NET MAUI**).

Combino rigor arquitetural (**Clean Architecture, SOLID, DDD tático e CQRS estrito**) com domínio profundo de **performance em bancos de dados relacionais (SQL Server, Oracle e PostgreSQL)**, infraestrutura resiliente (**Windows Server/IIS, Linux LPI, Docker, segurança de borda**) e sistemas modernos poliglotas (**Rust, Python, RAG com `pgvector`, servidores MCP e LLMs locais**). Experiência comprovada em ambientes transacionais de alta concorrência — incluindo plataformas corporativas B2B e sistemas de **leilões e concessões no ecossistema da B3 e setor elétrico** — aliada a **15+ anos como professor e mentor técnico** no Senac São Paulo e programa Microsoft *Students to Business (S2B)*.

<details>
  <summary><strong>🇺🇸 Read Executive Summary &amp; Profile in English (Click to expand)</strong></summary>
  <br />
  <blockquote>
    <p>
      <strong>Senior .NET Software Engineer &amp; Solutions Architect</strong> with <strong>21+ years in IT</strong> and <strong>11+ years building mission-critical enterprise software</strong> across the Microsoft stack (<strong>C#, ASP.NET Core, .NET 10, Blazor, .NET MAUI</strong>) and polyglot distributed systems (<strong>Rust, Python, Docker, Linux</strong>).
    </p>
    <ul>
      <li><strong>Architecture &amp; Backend:</strong> Clean Architecture, strict CQRS, SOLID, RESTful APIs, high-concurrency microservices, idempotent B2B integrations, and auction/concession platforms operating in the <strong>B3 (Brazilian Stock Exchange) &amp; energy sector</strong> ecosystem.</li>
      <li><strong>Database Performance &amp; Data Engineering:</strong> Execution plan diagnostics, composite indexing, temporal partitioning, deadlock resolution, and zero-downtime data migrations across <strong>SQL Server, Oracle, and PostgreSQL (including <code>pgvector</code>)</strong>.</li>
      <li><strong>Security, Infrastructure &amp; Applied AI:</strong> Real-time Intrusion Prevention Systems (IPS), IIS/Windows &amp; Linux hardening, Disaster Recovery (DR), self-hosted local LLM pipelines (<strong>Ollama GPU</strong>), semantic RAG, and <strong>Model Context Protocol (MCP)</strong> tooling.</li>
      <li><strong>Work Preference:</strong> Remote roles across Brazil &amp; LATAM / international async-first engineering teams (advanced technical English reading/writing).</li>
    </ul>
  </blockquote>
</details>

---

### 🏗️ Projetos Autorais &amp; Arquitetura Open-Source (Proof of Work)

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>🛡️ <a href="https://github.com/cassiorsp/CRSPIPS">CRSPIPS</a> — Real-Time IPS (.NET 10)</h4>
      <p>
        <img src="https://img.shields.io/badge/.NET_10-512BD4?style=flat-square&logo=dotnet&logoColor=white" alt=".NET 10" />
        <img src="https://img.shields.io/badge/Clean_Architecture-0F172A?style=flat-square" alt="Clean Architecture" />
        <img src="https://img.shields.io/badge/Cybersecurity-DC2626?style=flat-square" alt="Cybersecurity" />
      </p>
      <p>
        Sistema de Prevenção de Intrusão (IPS) em tempo real para <strong>Windows Server &amp; IIS</strong> estruturado em <strong>Clean Architecture</strong> (<code>Domain</code>, <code>Application</code>, <code>Infrastructure</code>, <code>Web</code>, <code>Worker</code>):
      </p>
      <ul>
        <li>Correlação contínua de logs do IIS, <code>HTTP.sys</code> e Eventos de Segurança do Windows.</li>
        <li>Automação direta no <strong>Windows Firewall</strong> com punição progressiva por reincidência e bloqueio híbrido (ativo/reativo).</li>
        <li>Geolocalização automatizada (MaxMind GeoLite2), feeds globais (Spamhaus/DShield), modo de simulação seguro e telemetria de CPU/RAM de Application Pools.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>⚙️ <a href="https://github.com/cassiorsp/CRSPVagas">CRSPVagas</a> — Distributed CQRS &amp; Local AI Engine</h4>
      <p>
        <img src="https://img.shields.io/badge/Rust_Axum_%2B_Tokio-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
        <img src="https://img.shields.io/badge/Python_%2B_Ollama-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/PostgreSQL_17-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL 17" />
      </p>
      <p>
        Plataforma distribuída 100% self-hosted aplicando <strong>Clean Architecture</strong> e <strong>CQRS estrito</strong> em arquitetura poliglota:
      </p>
      <ul>
        <li><strong>Engine Concorrente em Rust (Axum + SQLx + Tokio):</strong> Varredura assíncrona multi-fonte, normalização de URLs e deduplicação determinística via <code>SHA-256</code>.</li>
        <li><strong>Worker de IA Local em Python:</strong> Triagem sem custo de API via <strong>Ollama GPU</strong>, geração dinâmica de PDFs e automação auditável com Playwright.</li>
        <li><strong>Segurança Interoperável:</strong> Cofre de segredos com criptografia simétrica <strong>Fernet</strong> compartilhada entre Rust e Python + SPA em Vue.js 3.</li>
      </ul>
    </td>
  </tr>
</table>

> **P&D Aplicado em Sistemas Quantitativos & Tempo Real (B3 / FinTech):** Desenvolvimento de copilotos analíticos *read-only* de baixa latência (*WDOCopilot / CRSPTrade*) integrando **C#/.NET, Rust, FastAPI/WebSockets, Redis, PostgreSQL + `pgvector` (RAG)**, servidores **MCP** e inferência local em GPU.

---

### 📈 Destaques de Engenharia &amp; Impacto em Produção

* ⚡ **SQL Server Tuning Crítico (`45–50s → < 1s`):** Diagnóstico profundo de planos de execução em busca transacional multiloja de alta concorrência, eliminando gargalos severos via redesenho de índices compostos e particionamento temporal.
* 📦 **Desoneração de SGBD &amp; Arquitetura CDN + S3 (`Zero Data Loss`):** Concepção de CDN corporativa dedicada integrada a Object Storage S3 e criação de worker resiliente de migração em lotes transacionais (`500` registros/lote), extraindo gigabytes de anexos binários de dentro do banco de produção e reduzindo drasticamente janelas de backup e I/O.
* 🖼️ **Engenharia de Causa Raiz no Processamento de Mídia (`18 MB → < 800 KB`):** Identificação de falha do `GDI+` legado ao lidar com contêineres modernos `HEIC/HEIF` (~3.800 registros afetados) e implementação de pipeline isolado com `Magick.NET` (normalização EXIF, conversão sRGB e compressão otimizada).
* 🔄 **Integrações B2B Idempotentes em Escala:** Padronização de APIs e microsserviços com controle estrito de concorrência, idempotência na origem e observabilidade ativa de filas para operações varejistas críticas.

---

### 💼 Trajetória Profissional &amp; Mentoria

| Papel | Organização | Foco de Engenharia |
| :--- | :--- | :--- |
| **Senior Software Developer & .NET Architect** | **Donc Tecnologia** *(Remoto)* | Arquitetura e modernização de sistemas críticos em C#/.NET, APIs RESTful, Clean Architecture/CQRS, tuning de **SQL Server & Oracle**, Disaster Recovery (DR) e governança de alta disponibilidade (IIS/SSL). |
| **Senior Full-Stack C# Developer** | **Paradigma Business Solutions** *(Remoto)* | Engenharia de sistemas de missão crítica para **leilões e concessões no ambiente da B3 e setor elétrico**, com foco em alta performance, integridade transacional e escalabilidade .NET. |
| **Consultor de Engenharia de Software & Infra** | **CRSP Tecnologia** | Desenvolvimento corporativo sob medida em C#/.NET, tuning de SGBDs, automação de processos, redes corporativas e hardening de servidores Windows e Linux. |
| **Professor & Mentor de Engenharia de Software** | **Senac São Paulo / Microsoft S2B** *(15+ anos)* | Formação técnica prática em C#, POO, ASP.NET MVC, Clean Code, arquitetura de software, SQL Server e preparação oficial Microsoft (*Students to Business*). |

---

### 🛠️ Matriz Tecnológica

```text
├── Ecossistema .NET & Backend  : C# | .NET 10 / .NET Core / .NET Framework | ASP.NET Core | Web API | Blazor | .NET MAUI | Razor
├── Arquitetura & Padrões       : Clean Architecture | CQRS | SOLID | DDD (Tactical) | Microservices | REST | Idempotency
├── Bancos de Dados & Tuning    : SQL Server (Execution Plans, Indexing, Deadlocks) | Oracle | PostgreSQL 17 + pgvector | Redis | SQLite
├── Poliglota & Sistemas        : Rust (Axum, Tokio, SQLx) | Python (FastAPI, Playwright, Async Workers) | PowerShell | Bash
├── IA Aplicada & Agentes       : Local LLMs (Ollama GPU, Qwen) | RAG Semântico | Model Context Protocol (MCP) | Multi-Agent Workflows
├── Frontend & Web              : Vue.js 3 | Blazor | JavaScript / TypeScript | Bootstrap | HTML5 / CSS3
└── Cloud, DevOps & Segurança   : Docker | Linux (LPI 1 & 2) | Windows Server & IIS Tuning | Azure & AWS Foundations | S3 | pfSense
```

**Formação Acadêmica:** Graduação em Análise e Desenvolvimento de Sistemas — *Universidade Anhembi Morumbi*