<div align="center">
  <h1>Olá, eu sou Cássio Rodrigo! 👋</h1>
  <h3>Senior Software Developer | .NET Systems Architect | Database & Infrastructure Specialist</h3>
  <p>
    <em>"Engenharia de software pragmática: unindo rigor arquitetural, alta performance e resiliência de infraestrutura crítica."</em>
  </p>
  
  <p>
    <a href="https://linkedin.com/in/cassiorsp" target="_blank">
      <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn Badge"/>
    </a>
    <a href="mailto:cassiorsp@gmail.com">
      <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Badge"/>
    </a>
    <a href="https://donc.com.br/" target="_blank">
      <img src="https://img.shields.io/badge/Donc-Senior_Architect-0052CC?style=for-the-badge&logo=dotnet&logoColor=white" alt="Donc Badge"/>
    </a>
  </p>
</div>

<br />

### 🎯 Sobre Mim
Com mais de **21 anos de experiência em TI** e **11+ anos focados exclusivamente em engenharia e desenvolvimento de software corporativo**, atuo na concepção, modernização e governança técnica de aplicações de alta criticidade.

Minha abordagem combina o domínio profundo do **ecossistema Microsoft Enterprise (.NET, C#, ASP.NET Core, CQRS)** com a solidez de quem domina **banco de dados em alta escala, redes corporativas e infraestrutura de servidores (Windows Server/IIS, Linux, Docker, pfSense)**. Além disso, acumulo mais de 12 anos dedicados à formação e mentoria técnica de novos engenheiros de software (Senac e parceria Microsoft / Students to Business).

---

### 💼 Atuação & Engenharia na Prática

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🏢 <a href="https://donc.com.br/">Donc</a></h3>
      <strong>Senior Software Developer & .NET Architect</strong>
      <br><br>
      Arquitetura, sustentação e governança de ambientes de produção de alta concorrência:
      <ul>
        <li><strong>Modernização e Backend:</strong> Evolução de ecossistema .NET legado e moderno, APIs RESTful orientadas a domínio e microsserviços.</li>
        <li><strong>Performance Tuning:</strong> Otimização de consultas críticas e DDL/índices em <strong>SQL Server</strong> e <strong>Oracle</strong>.</li>
        <li><strong>Disponibilidade e DR:</strong> Governança de rotinas preventivas de Hosts, Disaster Recovery (DR) e provisionamento seguro (IIS, App Pools, SSL).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎓 <a href="https://www.sp.senac.br/senac-jundiai">Senac São Paulo</a></h3>
      <strong>Professor e Mentor de Tecnologia</strong>
      <br><br>
      Capacitação técnica corporativa e formação de engenheiros:
      <ul>
        <li><strong>Formação Enterprise:</strong> Ensino de C#, POO, ASP.NET MVC, Clean Code e SQL Server.</li>
        <li><strong>Microsoft S2B:</strong> Instrutor do programa <em>Students to Business</em> para certificações oficiais Microsoft MTA.</li>
        <li><strong>Mentoria Prática:</strong> Foco em resolução de problemas reais de mercado, boas práticas e arquitetura de software.</li>
      </ul>
    </td>
  </tr>
</table>

---

### 🚀 Destaques de Engenharia & Cases Reais

* ⚡ **SQL Server Tuning de Alto Impacto:** Diagnóstico e erradicação de gargalo crítico de busca multiloja em base transacional, reduzindo o tempo de resposta de **45–50s para resposta imediata (< 1s)** através de reestruturação de planos de execução, índices compostos e particionamento temporal.
* 📦 **CDN Dedicada & Desoneração de SGBD:** Arquitetura de CDN corporativa (`cdn.donc.com.br`) integrada a storage externo (**Wasabi S3**), retirando gigabytes de fotos de OS, assinaturas e comprovantes de dentro do banco de produção, reduzindo drasticamente o peso de backups e o custo de I/O.
* 🛡️ **Migração Transacional Segura:** Criação de job resiliente (`RetirarArquivosDB`) em lotes de 500 registros, com levantamento de dependências críticas e trava transacional garantindo **zero perda de dados**.
* 🔍 **Debugging de Causa Raiz & Magick.NET:** Diagnóstico de bug legado com ~3.800 fotos corrompidas no Admin causadas pela limitação do GDI+ nativo com contêineres HEIC/HEIF de smartphones modernos; implementação de conversor isolado com `Magick.NET` (correção EXIF, sRGB e JPEG), reduzindo arquivos de **até 18 MB para menos de 800 KB**.
* 🔄 **Integração B2B Segura & Idempotência:** Padronização de microsserviços e APIs com controle rigoroso de concorrência, idempotência e bloqueio de duplicidade na origem (LojasMM, Cybelar, Solar Magazine) com monitoramento ativo de filas de integração.

---

### 🛠️ Stack Tecnológico

```text
├── Backend & Arquitetura    : C# | .NET Core | .NET Framework | ASP.NET Core | CQRS | Clean Architecture | MVC | Blazor | Razor Pages
├── Bancos de Dados & Tuning : SQL Server (Tuning, Profiling, Deadlocks) | Oracle Database | SQLite | MySQL
├── Infra & Servidores       : Windows Server | IIS (Pool Tuning) | pfSense | Linux (LPI) | Cisco CCNA (Routing/Switching)
├── Containers & Telemetria  : Docker | Grafana | Shell Scripting | PowerShell | CI/CD | Git
├── Cloud & Storage          : Microsoft Azure (AZ-900) | AWS Cloud Foundations | Wasabi S3
├── Frontend & Mobile        : .NET MAUI | React Native | Vue.js | Vite | Redux | JavaScript (ES6+) | Bootstrap
└── AI-Assisted Engineering  : Claude | Model Context Protocol (MCP) | Sequential Thinking
