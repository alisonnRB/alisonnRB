# Olá, eu sou o Álison 👋

**Desenvolvedor Backend Python · Identidade Digital e IAM**<br>
OpenID Federation · OpenID Connect · OAuth 2.0 · SAML 2.0 · SATOSA · Keycloak

[![LinkedIn](https://img.shields.io/badge/LinkedIn-alisonrbatista-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alisonrbatista/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-alisonbatista.vercel.app-111111?style=flat-square&logo=vercel&logoColor=white)](https://alisonbatista.vercel.app)
[![E-mail](https://img.shields.io/badge/E--mail-alisonbatista.contato%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:alisonbatista.contato@gmail.com)

Construo serviços de backend em Python para autenticação federada: o tipo de infraestrutura que permite que uma pessoa use o login da própria instituição para acessar serviços de outras. Também contribuo com projetos open source de identidade, incluindo o SDK oficial de OpenID Federation do governo italiano.

🔎 **Aberto a vagas** de Desenvolvedor Backend, Python ou IAM / Identidade Digital: remoto, híbrido ou presencial no RS.

---

## 🏛️ O que faço hoje: CAFe 2.0 no GT-BAITA (IFRS + RNP)

O [GT-BAITA](https://gt-baita.ifrs.edu.br) está modernizando a CAFe, a federação acadêmica de identidade do Brasil, com **OpenID Federation**, sem perder a compatibilidade com o legado SAML. Minha parte:

- Plugins de backend e frontend de **OpenID Federation para o proxy SATOSA**, o núcleo do barramento.
- **Arquitetura multitenant** (padrão Factory): qualquer serviço cadastrado faz login com qualquer provedor da federação, sem reconfigurar o proxy.
- **Microsserviço** que publica Entity Configurations dinamicamente a partir da API do sistema de gestão.
- **IdP as a Service** em produção com Keycloak: NameID persistente por serviço, ForceAuthn, verificação de assinatura de metadados e dados pessoais fora dos logs.
- Entrada de instituições em produção com **Terraform, LDAPS, nginx e CI**, e o piloto de integração com a **eduGAIN**.

## 🌍 Contribuições open source

| Projeto | Contribuição |
|---|---|
| [italia/spid-cie-oidc-django](https://github.com/italia/spid-cie-oidc-django/pull/333) · SDK oficial de OpenID Federation do governo italiano | PR aceito: refatoração do `TrustChainBuilder` (busca recursiva em profundidade) e correção na validação das requisições de autorização. 6 issues de conformidade com a especificação, todas resolvidas |
| [italia/iam-proxy-italia](https://github.com/italia/iam-proxy-italia/pull/288) · proxy de IAM do governo italiano | Suporte a múltiplas Trust Anchors no backend OIDC, incorporado ao projeto oficial |
| [GT-BAITA/satosa-federation](https://github.com/GT-BAITA/satosa-federation) · fork do projeto da SUNET | Compatibilidade de metadados com SPID/CIE e verificação de audience configurável |
| [IdentityPython/pyop](https://github.com/IdentityPython/pyop) | Correção de uma regressão da versão 3.5.0 no modo stateless (em revisão) |

## 🛠️ Stack

**Backend e identidade**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square&logo=sqlalchemy&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white)
![OpenID](https://img.shields.io/badge/OpenID_Federation_%2F_OIDC-F78C40?style=flat-square&logo=openid&logoColor=white)
![SAML](https://img.shields.io/badge/SAML_2.0-555555?style=flat-square)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)

**Infraestrutura**<br>
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?style=flat-square&logo=gitlab&logoColor=white)

**Também uso** (front-end e projetos freelance)<br>
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)

## 📂 Projetos pessoais (com demo ao vivo)

| Projeto | O que é | Stack | Links |
|---|---|---|---|
| **IHM** | Rede social para escrever e ler livros por capítulos, com chat em tempo real | React, PHP 8.2, WebSocket, login OIDC com Keycloak, Docker | [demo](https://ihm-teal.vercel.app) · [código](https://github.com/alisonnRB/IHM) |
| **LookJeans** | E-commerce de moda plus size com painel administrativo e checkout em transação | Laravel, Inertia, React, MariaDB, PHPUnit | [demo](https://lookjean.onrender.com) · [código](https://github.com/alisonnRB/LookJean) |
| **myQuest** | Quizzes de estudo gerados com IA, com saída estruturada validada no servidor | Node.js, Express, Angular, TypeScript, Gemini, Zod | [demo](https://my-quest-iota.vercel.app) · [código](https://github.com/alisonnRB/myQuest) |
| **Palabraria** | Dicionário ilustrado de espanhol com fluxo de moderação por professores | Laravel, React, MariaDB, Caddy | [demo](https://palabraria.vercel.app) · [código](https://github.com/alisonnRB/palabraria) |
| **Color Analist** | Extrai a paleta de cores de imagens (k-means em OKLab), com contraste WCAG | Laravel, Vue 3, Pinia, Docker | [demo](https://color-analist.vercel.app) · [código](https://github.com/alisonnRB/Color-Analist) |

Todos os projetos, com prints e detalhes, estão no meu **[portfólio](https://alisonbatista.vercel.app)**.

## 🎓 Formação

Técnico em Informática e graduando em Análise e Desenvolvimento de Sistemas no **IFRS**.

## 🐍 Minhas contribuições, versão cobrinha

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/alisonnRB/alisonnRB/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/alisonnRB/alisonnRB/output/github-snake.svg" />
  <img alt="Cobrinha comendo o gráfico de contribuições do GitHub" src="https://raw.githubusercontent.com/alisonnRB/alisonnRB/output/github-snake.svg" />
</picture>

---

<details>
<summary><strong>🇺🇸 English</strong></summary>

<br>

**Python Backend Developer · Digital Identity & IAM** (OpenID Federation, OIDC, OAuth 2.0, SAML 2.0, SATOSA, Keycloak).

At **GT-BAITA** (IFRS + RNP, Brazil's national research and education network) I build **CAFe 2.0**, the modernization of Brazil's academic identity federation with OpenID Federation while staying compatible with legacy SAML: OpenID Federation plugins for the SATOSA proxy, a multitenant proxy architecture, an Entity Configuration microservice, a production SaaS IdP on Keycloak, institution onboarding with Terraform/LDAPS/CI, and the eduGAIN integration pilot.

Open source: merged PR in the Italian government's official OpenID Federation SDK ([spid-cie-oidc-django](https://github.com/italia/spid-cie-oidc-django/pull/333)), code adopted into [iam-proxy-italia](https://github.com/italia/iam-proxy-italia/pull/288), plus contributions to satosa-federation and IdentityPython's pyop.

🔎 **Open to** Backend, Python or IAM / Digital Identity roles: remote, hybrid or on-site in southern Brazil. Reach me on [LinkedIn](https://www.linkedin.com/in/alisonrbatista/) or by [email](mailto:alisonbatista.contato@gmail.com).

Projects with live demos (IHM, LookJeans, myQuest, Palabraria, Color Analist) are in my **[portfolio](https://alisonbatista.vercel.app)**.

</details>
