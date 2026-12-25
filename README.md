<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,100:0EA5E9&height=200&section=header&text=Ronaldo%20Moreira&fontSize=46&fontColor=FFFFFF&fontAlignY=36&desc=Desenvolvedor%20Full%20Stack&descSize=18&descAlignY=56&animation=fadeIn" width="100%" alt="Ronaldo Moreira, desenvolvedor full stack" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=0EA5E9&center=true&vCenter=true&width=640&lines=Backend+%C2%B7+Mobile+%C2%B7+Web;App%2C+painel+e+API+em+produ%C3%A7%C3%A3o;Filas%2C+tempo+real+e+IA+no+atendimento" alt="Backend, mobile e web" />

<p>
  <a href="https://www.linkedin.com/in/ronaldo-moreira-240970292/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ronaldo00filho@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

## 👨‍💻 Sobre mim

Sou **formado em Análise e Desenvolvimento de Sistemas pela Unifor** e faço **pós-graduação em Engenharia de Software na Estácio**.

Trabalho na **Softway Fibra**, provedor de internet em **Maranguape (CE)**, desenvolvendo os sistemas da empresa. Um deles é a **Central do Assinante**, um **aplicativo para Android e iOS** que desenvolvo de ponta a ponta junto com o painel de atendimento e o backend, do banco de dados à tela do celular.

Gosto de construir sistemas que vão para produção e continuam de pé com uso real: com filas, testes de carga, segurança e gente usando todo dia.

- 💼 **Trabalho na:** Softway Fibra, em Maranguape (CE)
- 🎓 **Formação:** graduação em ADS (Unifor) e pós em Engenharia de Software (Estácio, em andamento)
- 🔭 **Trabalhando em:** atendimento automático com IA e integração com o WhatsApp
- 🌱 **Estudando:** Spring Boot, Ciência de Dados e Inteligência Artificial
- 🎯 **Interesses:** desenvolvimento full stack, sistemas distribuídos, automação e IA aplicada

## 🚀 Projeto em destaque: Central do Assinante Softway

> Aplicativo para **Android e iOS** e plataforma de atendimento que os clientes da Softway Fibra usam no dia a dia, **em produção**.
> O código é privado (produto da empresa); aqui está o que ela faz e como foi construída.

<div align="center">

| **300+** | **800+** | **3** | **7** |
|:-:|:-:|:-:|:-:|
| commits | testes automatizados | aplicações (mobile, web e API) | serviços em Docker |

</div>

| 📱 App do assinante | 🖥️ Painel de atendimento | ⚙️ Backend |
|:--|:--|:--|
| **Android e iOS · Expo · React Native** | **Next.js · React** | **Node.js · Express 5 · TypeScript** |
| Faturas com Pix e código de barras, consumo de internet, chat ao vivo com áudio, foto e vídeo, campanhas e notificações push | Atendimento em tempo real por setor, tags, monitoramento das conversas, chat interno, mensagens prontas, envio em massa e avaliação dos atendentes | API REST e WebSocket, workers com filas, IA, integração com o ERP do provedor e com o WhatsApp |

### ✨ Destaques técnicos

- 🤖 **Atendimento automático com IA** (Claude, da Anthropic) usando *tool calling*: a IA consulta o ERP, envia a 2ª via do boleto, faz o desbloqueio de confiança, avisa sobre quedas na região e encaminha o cliente para o setor certo, já com protocolo.
- 💬 **WhatsApp Cloud API (Meta)** com vários números, triagem automática, conexão do número pelo login da Meta e pesquisa de satisfação de 1 a 10 ao fim do atendimento.
- 🎙️ **Transcrição dos áudios** enviados no chat (Whisper via Groq).
- ⚡ **Tempo real** com Socket.IO e adaptador Redis: API e workers falam com os mesmos clientes conectados.
- 📨 **Mensageria com RabbitMQ**: filas para chat, push e arquivamento, com prioridade, ordem garantida por conversa, idempotência no Redis e fila de mensagens mortas (DLQ) com reprocessamento.
- 🗄️ **Dados**: PostgreSQL com Drizzle ORM (31 migrações versionadas), MongoDB para o histórico das conversas e Cloudflare R2 para mídia e arquivamento, com backup automático e política de retenção.
- 🔐 **Segurança**: 2FA (TOTP) para administradores, JWT com revogação de sessão, níveis de permissão, rate limiting, Helmet e auditoria com base no OWASP.
- 🔔 **Notificações push** (Expo + Firebase) com fila prioritária para mensagens de atendimento.
- 🧪 **Qualidade**: mais de 800 testes automatizados (`node:test` + PGlite), testes em loop com semente aleatória e teste de carga com 300 clientes simultâneos.
- 🐳 **Infraestrutura**: Docker Compose com API, worker, PostgreSQL, MongoDB, Redis, RabbitMQ e backup, atrás de Nginx em VPS Linux.

<details>
<summary><b>🗺️ Ver a arquitetura</b></summary>
<br/>

```mermaid
flowchart LR
    APP["📱 App Android e iOS<br/>Expo · React Native"]
    PAINEL["🖥️ Painel de atendimento<br/>Next.js"]
    WA["💬 WhatsApp<br/>Cloud API da Meta"]
    API["⚙️ API<br/>Express 5 · TypeScript"]
    WORKER["🔁 Workers"]
    IA["🤖 IA<br/>Claude + Whisper"]
    ERP["🏢 ERP do provedor<br/>Hubsoft"]
    MQ[("RabbitMQ")]
    REDIS[("Redis")]
    PG[("PostgreSQL")]
    MONGO[("MongoDB")]
    R2[("Cloudflare R2")]

    APP <-->|REST + Socket.IO| API
    PAINEL <-->|REST + Socket.IO| API
    WA -->|webhooks| API
    API --> IA
    API --> ERP
    API --> PG
    API <--> REDIS
    API -->|publica| MQ
    MQ -->|consome| WORKER
    WORKER --> REDIS
    WORKER --> MONGO
    WORKER --> R2
    WORKER -.->|push| APP
```

</details>

## 🧩 Outros sistemas na Softway Fibra

| Sistema | Stack |
|:--|:--|
| 🚗 **Rastreador veicular**: frota e motoristas no mapa | NestJS · GraphQL · BullMQ · Next.js · Leaflet |
| 🤝 **Sistema de indicações** | Go (Gin) · Next.js |
| 🛠️ **SoftwayDesk** | Java · Spring Boot |
| 🌐 **Landing page** com globo 3D | Next.js · Three.js |
| 📅 **Agenda** | Next.js · React Query · Ant Design |
| 📶 **Teste de velocidade** próprio | LibreSpeed · Nginx · Docker |

**Projetos acadêmicos:** sistema de gerenciamento de produtos 📦 e sistema para hotéis de pets 🐾.

## 🛠️ Tecnologias

<div align="center">

**Linguagens**<br/>
<img src="https://skillicons.dev/icons?i=ts,js,java,python,go&perline=10" alt="TypeScript, JavaScript, Java, Python, Go" />

**Frontend e mobile**<br/>
<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,threejs,html,css&perline=10" alt="React, Next.js, Tailwind, Three.js, HTML, CSS" />

**Backend**<br/>
<img src="https://skillicons.dev/icons?i=nodejs,express,nestjs,spring,flask,graphql&perline=10" alt="Node.js, Express, NestJS, Spring, Flask, GraphQL" />

**Dados e mensageria**<br/>
<img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,rabbitmq,mysql&perline=10" alt="PostgreSQL, MongoDB, Redis, RabbitMQ, MySQL" />

**Infra e ferramentas**<br/>
<img src="https://skillicons.dev/icons?i=docker,nginx,linux,cloudflare,firebase,git,github&perline=10" alt="Docker, Nginx, Linux, Cloudflare, Firebase, Git, GitHub" />

<br/>

<img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
<img src="https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white" alt="Expo" />
<img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
<img src="https://img.shields.io/badge/Drizzle_ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black" alt="Drizzle ORM" />
<img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude API" />
<img src="https://img.shields.io/badge/WhatsApp_Cloud_API-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp Cloud API" />

</div>

## 📊 Atividade

<div align="center">

<img src="https://streak-stats.demolab.com?user=Ronaldo-j&theme=tokyonight&hide_border=true&locale=pt_BR" alt="Sequência de contribuições do Ronaldo-j" />

</div>

## 📫 Contato

Estou sempre aberto a novos desafios e oportunidades. Bora conversar!

- **Email:** ronaldo00filho@gmail.com
- **LinkedIn:** [linkedin.com/in/ronaldo-moreira-240970292](https://www.linkedin.com/in/ronaldo-moreira-240970292/)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,100:0F172A&height=110&section=footer" width="100%" alt="" />
