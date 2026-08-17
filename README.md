<p align="center">
  <img src="./assets/logo.png" alt="Fácil Acesso" width="320" />
</p>

# Sistema de Controle de Acessos — Case Study

> Case study técnico de um sistema de controle de acesso físico (catracas +
> leitor facial) para um cliente do setor hospitalar, com arquitetura pensada
> para evoluir para um produto SaaS multi-tenant.
>
> O nome do cliente e qualquer dado de ambiente real (IPs, domínios,
> credenciais) foram omitidos deste documento por confidencialidade. O
> conteúdo abaixo descreve arquitetura e decisões de engenharia, não dados
> operacionais do cliente.

## Contexto

Um hospital precisava modernizar o controle de acesso físico de suas
unidades: substituir processos manuais por catracas integradas a cartões e
reconhecimento facial, com um painel administrativo para gestão de pessoas,
permissões, equipamentos e auditoria.

A restrição mais dura do projeto: o SDK do fabricante das catracas
(TopData) só roda em **Windows, 32 bits**, via `P/Invoke` sobre uma DLL
nativa — sem equivalente para Linux. Qualquer decisão de arquitetura
precisava acomodar essa peça de hardware sem forçar o resto do sistema a
seguir a mesma limitação.

## Arquitetura

```mermaid
graph TB
  subgraph Cloud["Backend (Node.js / NestJS)"]
    API["API"]
    DB[("PostgreSQL")]
    ADMIN["Painel Admin (React)"]
    API --- DB
    ADMIN -->|"REST + WebSocket"| API
  end

  subgraph Local["PC da recepção (Windows)"]
    BRIDGE["Bridge C# (.NET Framework, x86)"]
  end

  subgraph HW["Hardware"]
    CAT["Catraca (SDK nativo, TCP)"]
    FAC["Leitor facial (HTTP)"]
  end

  API <-->|"HTTP"| BRIDGE
  BRIDGE <-->|"P/Invoke"| CAT
  BRIDGE <-->|"HTTP + callback"| FAC
```

O sistema é um monorepo dividido em quatro aplicações, cada uma isolada por
responsabilidade:

- **`api`** — backend de regras de negócio (pessoas, permissões,
  equipamentos, auditoria). Sem contato direto com o hardware.
- **`admin`** — painel administrativo web, consumindo a API via REST e
  WebSocket para eventos em tempo real (giros, negações de acesso).
- **`bridge-catraca`** — serviço dedicado em C#, headless, que fala
  diretamente com o SDK nativo da catraca e com o leitor facial. Existe
  exclusivamente porque o SDK do fabricante não roda fora do Windows x86; é
  tratado como integração externa, não como parte do domínio de negócio.
- **`web`** — frontend auxiliar (landing/portal complementar).

## Decisões de engenharia

- **Isolar a dependência nativa em um processo próprio.** Em vez de tentar
  encaixar o SDK Windows/x86 dentro do backend principal (que precisa rodar
  em qualquer ambiente), ele foi isolado num serviço C# dedicado que expõe
  uma API HTTP simples para o backend consumir. Isso mantém o backend livre
  de uma dependência de plataforma que não é dele.
- **Reaproveitar a máquina de estados já validada pelo fabricante.** O
  exemplo oficial da SDK (aplicação WinForms) já implementava corretamente o
  fluxo conectar → configurar → polling → validar → liberar → monitorar
  giro → reconectar em falha. Em vez de reescrever essa lógica do zero, ela
  foi extraída para o serviço headless, removendo apenas a camada de UI.
- **Decisão de acesso na borda, não na nuvem.** Para a evolução do projeto
  em direção a um modelo SaaS, o desenho assume que a catraca **nunca pode
  depender de internet para liberar uma pessoa**: o agente local mantém um
  espelho dos dados de permissão e decide offline, reportando eventos para a
  nuvem de forma assíncrona (fila local + descarregamento quando a conexão
  volta). A nuvem é fonte da verdade e sincroniza para baixo; nunca decide
  em tempo real no caminho crítico.
- **Framework de arquitetura interno.** Módulos do backend seguem uma
  convenção própria de camadas (domínio, aplicação, infraestrutura,
  apresentação, contratos) para manter consistência entre módulos à medida
  que o sistema cresce (dashboard, cadastro de pessoas, permissões,
  relatórios, auditoria).

## Stack técnica

| Camada | Tecnologias |
|---|---|
| Backend (`api`) | NestJS, Fastify, Drizzle ORM, PostgreSQL, JWT/Argon2, WebSockets |
| Painel (`admin`) | React, TanStack Router/Query, React Hook Form + Zod, Tailwind CSS |
| Integração de hardware (`bridge-catraca`) | C#, .NET Framework 4.8 (x86), P/Invoke |
| Infra do monorepo | pnpm workspaces, Turborepo |

## Status

Projeto em desenvolvimento ativo. Módulos de gestão (pessoas, permissões,
equipamentos, relatórios, auditoria) implementados sobre o esqueleto de
integração bridge ↔ API; evolução para modelo SaaS multi-tenant está
desenhada e documentada, não implementada.

## Sobre este repositório

O código-fonte deste projeto é proprietário e não está incluído neste
repositório público. Este documento é um case study técnico da arquitetura
e das decisões de engenharia do sistema.
