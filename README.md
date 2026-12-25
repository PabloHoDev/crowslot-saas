<div align="center">

# Crowslot

**Clientes, serviços, equipe e agenda para salões e barbearias, em um SaaS multi-tenant.**

[![CI](https://github.com/PabloHoDev/crowslot-saas/actions/workflows/ci.yml/badge.svg)](https://github.com/PabloHoDev/crowslot-saas/actions/workflows/ci.yml)
![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![TypeScript strict](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-17-4169E1?logo=postgresql&logoColor=white)
![Prisma 7](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)

[Visão geral](#visão-geral) ·
[Status](#status-do-projeto) ·
[Stack](#stack) ·
[Arquitetura](#arquitetura) ·
[Segurança](#segurança) ·
[Como rodar](#como-rodar) ·
[Qualidade](#testes-e-qualidade) ·
[Roadmap](#roadmap) ·
[Contribuição](#contribuição)

</div>

---

## Visão geral

No Crowslot, cada salão ou barbearia tem um espaço próprio, com equipe, clientes e catálogo de
serviços. Uma pessoa pode participar de vários espaços, com um papel diferente em cada um.

É um projeto de portfólio, voltado aos problemas de um SaaS B2B real:

| Problema                                      | Como o projeto resolve                                                                 |
| --------------------------------------------- | -------------------------------------------------------------------------------------- |
| Uma empresa não pode ver os dados de outra    | Contexto resolvido no servidor e [chaves estrangeiras compostas](#isolamento-de-dados) |
| Dois agendamentos não podem ocupar o horário  | [Exclusion constraint](#agenda-sem-sobreposição) no PostgreSQL                         |
| Cada pessoa só faz o que o papel dela permite | [Matriz de permissões](#controle-de-acesso) única, testada e verificada no servidor    |
| Requisições simultâneas não podem burlar cota | [Trava por organização](#limites-de-plano) no cadastro de clientes e serviços          |

## Status do projeto

**Em desenvolvimento.** A base do SaaS e os cadastros estão prontos. A agenda é a etapa atual, e
ainda não há versão publicada.

| Módulo                | Situação       | O que inclui                                                                  |
| --------------------- | -------------- | ----------------------------------------------------------------------------- |
| Autenticação          | ✅ Pronto      | Link mágico por e-mail e login com Google                                     |
| Organizações e equipe | ✅ Pronto      | Criação de espaço, convites por e-mail, papéis e troca de espaço              |
| Clientes              | ✅ Pronto      | Cadastro, busca por nome, telefone ou e-mail, paginação e histórico           |
| Serviços              | ✅ Pronto      | Catálogo com duração e preço, desativação sem perder histórico                |
| Painel                | 🟡 Parcial     | Agendamentos do dia, próximos horários, atendimentos e receita do mês         |
| Agenda                | 🔵 Etapa atual | Banco modelado e protegido; faltam as telas e as regras de criação            |
| Cobrança com Stripe   | ⚪ Planejado   | Limites por plano já funcionam; checkout, portal e webhooks ainda não existem |
| Testes de integração  | ⚪ Planejado   | Hoje há testes unitários                                                      |
| Deploy                | ⚪ Planejado   | Vercel e Neon, com preview e produção separados                               |

Os próximos passos, com as issues, estão no [roadmap](#roadmap).

## Stack

| Camada         | Tecnologia                                                           |
| -------------- | -------------------------------------------------------------------- |
| Aplicação      | Next.js 16 (App Router, Server Components, Server Actions), React 19 |
| Linguagem      | TypeScript em modo `strict`                                          |
| Interface      | Tailwind CSS 4, shadcn/ui sobre Base UI, modo escuro                 |
| Banco de dados | PostgreSQL (Neon ou Docker), Prisma 7 com driver adapter             |
| Autenticação   | Auth.js v5, com sessões no banco                                     |
| Validação      | Zod 4, nas entradas e nas variáveis de ambiente                      |
| E-mail         | Resend                                                               |
| Qualidade      | Vitest, ESLint, Prettier, GitHub Actions, Gitleaks                   |

## Arquitetura

```mermaid
flowchart LR
    B[Navegador] --> P["proxy.ts<br/>há cookie de sessão?"]
    P --> A["Páginas e Server Actions<br/>validação com Zod"]
    A --> T["getOrgContext<br/>sessão + participação"]
    T --> S["src/server<br/>permissão + regra de negócio"]
    S --> D[("PostgreSQL<br/>FKs compostas e constraints")]
```

O `proxy.ts` só evita renderizações inúteis. A autorização acontece no servidor, perto dos dados,
e o banco é a última linha de defesa.

### Isolamento de dados

Toda tabela de negócio tem `organization_id`, e toda leitura ou escrita parte de um `OrgContext`
resolvido no servidor ([`tenant.ts`](src/server/tenant.ts)). O ID da organização **nunca** vem do
cliente.

Para o caso de algum código esquecer um filtro, as relações entre entidades de negócio usam chaves
estrangeiras compostas:

```sql
FOREIGN KEY (client_id, organization_id) REFERENCES clients (id, organization_id)
```

Assim, o PostgreSQL recusa um agendamento da organização A que aponte para um cliente da B. Quem
abre o endereço de uma organização da qual não participa recebe **404**, e não 403, para não
revelar que ela existe.

### Agenda sem sobreposição

Verificar conflito de horário só na aplicação deixa uma condição de corrida: duas requisições
simultâneas passam pela checagem, e as duas gravam. Por isso a regra fica no banco:

```sql
EXCLUDE USING gist (
  professional_id WITH =,
  tstzrange(starts_at, ends_at, '[)') WITH &&
) WHERE (status <> 'CANCELED');
```

O intervalo semiaberto `[início, fim)` permite marcar 10h–11h e 11h–12h em sequência.

### Controle de acesso

A matriz completa fica em [`rbac.ts`](src/lib/rbac.ts). A interface esconde o que a pessoa não pode
fazer, mas quem decide é o servidor.

| Ação                             | `OWNER` | `ADMIN` | `MEMBER` |
| -------------------------------- | :-----: | :-----: | :------: |
| Ver, cadastrar e editar clientes |   ✅    |   ✅    |    ✅    |
| Excluir clientes                 |   ✅    |   ✅    |    —     |
| Gerenciar serviços               |   ✅    |   ✅    |    —     |
| Ver a receita do mês             |   ✅    |   ✅    |    —     |
| Convidar e remover membros       |   ✅    |   ✅    |    —     |

Cada pessoa só convida ou remove papéis **estritamente inferiores** ao seu: um `ADMIN` não remove o
`OWNER` nem outro `ADMIN`, e ninguém convida um novo `OWNER`.

### Limites de plano

| Recurso         | Free | Pro       |
| --------------- | ---: | --------- |
| Clientes        |   50 | Ilimitado |
| Pessoas         |    2 | 15        |
| Serviços ativos |   10 | Ilimitado |

Os limites ficam no código ([`plans.ts`](src/lib/plans.ts)). Em clientes e serviços, a contagem e a
gravação ocorrem na mesma transação, sob `pg_advisory_xact_lock`. Nos convites, os pendentes também
contam, mas ainda falta a trava ([#12](https://github.com/PabloHoDev/crowslot-saas/issues/12)).

### Outras decisões

- **Dinheiro em centavos**, sempre inteiro. O agendamento guarda o próprio preço, então reajustar um
  serviço não altera a receita passada.
- **Datas no fuso da organização.** "Hoje" e "este mês" seguem o fuso do salão, não o do servidor
  ([`dates.ts`](src/lib/dates.ts)).
- **Server Actions padronizadas.** Erros de validação, permissão e plano viram mensagens claras; os
  inesperados vão para o log, sem expor detalhes ([`action.ts`](src/server/action.ts)).

### Estrutura de pastas

```text
prisma/
├── schema.prisma          # modelagem
├── migrations/            # SQL versionado, inclusive constraints manuais
├── sql/app-role.sql       # papel de menor privilégio usado pelo app
└── seed.ts                # salão de demonstração
src/
├── app/                   # rotas (App Router)
│   ├── (auth)/login/      # link mágico e Google
│   ├── onboarding/        # criação da organização
│   ├── convite/[token]/   # aceite de convite
│   └── app/[slug]/        # área logada de cada organização
├── components/            # interface compartilhada
├── lib/                   # regras puras e validações, com testes ao lado
├── server/                # acesso a dados e regras de negócio
└── proxy.ts               # checagem inicial de sessão
```

## Segurança

- **Convites:** token de 256 bits, do qual o banco guarda só o hash SHA-256. Vale por 7 dias, uma
  única vez e apenas para o e-mail convidado.
- **Rate limit no PostgreSQL:** limita links de login por e-mail e por IP, além de convites, com um
  `UPSERT` atômico e sem Redis ([`rate-limit.ts`](src/server/rate-limit.ts)).
- **Menor privilégio:** o papel `crowslot_app` só lê e escreve dados. Alterar tabelas cabe ao dono do
  banco, usado nas migrations ([`app-role.sql`](prisma/sql/app-role.sql)).
- **Auditoria:** ações sensíveis são registradas com autor e data.
- **Entradas validadas:** slugs, IDs e tokens vindos do navegador passam por Zod, e o redirecionamento
  após o login só aceita destinos seguros ([`safe-redirect.ts`](src/lib/safe-redirect.ts)).
- **Cabeçalhos HTTP:** proteção contra clickjacking, `nosniff`, `Referrer-Policy` e HSTS
  ([`next.config.ts`](next.config.ts)).
- **CI:** actions fixadas por SHA, permissões mínimas e Gitleaks em todo o histórico.

As melhorias conhecidas estão nas
[issues de segurança](https://github.com/PabloHoDev/crowslot-saas/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity).

## Como rodar

**Requisitos:** Node.js 22 ou superior e Docker. No lugar do Docker, serve qualquer PostgreSQL, como
o do [Neon](https://neon.tech).

**1. Clone e instale**

```bash
git clone https://github.com/PabloHoDev/crowslot-saas.git
cd crowslot-saas
cp .env.example .env
npm install
```

**2. Configure o `.env`**

Para usar o banco do Docker, ajuste estas linhas:

```dotenv
DATABASE_URL="postgresql://crowslot:crowslot@localhost:5432/crowslot"
DIRECT_URL=""
```

Depois, gere o segredo das sessões com `npx auth secret`.

**3. Prepare o banco e inicie**

```bash
docker compose up -d     # PostgreSQL local
npm run db:deploy        # aplica as migrations
npm run db:seed          # opcional: dados de demonstração
npm run dev              # http://localhost:3000
```

**4. Entre no sistema**

Com o seed, use `demo@example.com`. Sem `RESEND_API_KEY`, o link de acesso aparece **no terminal**,
o que dispensa contas externas em desenvolvimento.

### Variáveis de ambiente

| Variável                                | Obrigatória    | Uso                                                |
| --------------------------------------- | -------------- | -------------------------------------------------- |
| `DATABASE_URL`                          | Sim            | Conexão da aplicação                               |
| `AUTH_SECRET`                           | Sim            | Segredo do Auth.js, com pelo menos 32 caracteres   |
| `DIRECT_URL`                            | Não            | Conexão das migrations, se a principal usar pooler |
| `AUTH_GOOGLE_ID` e `AUTH_GOOGLE_SECRET` | Não            | Login com Google; sem elas, o botão não aparece    |
| `RESEND_API_KEY`                        | Só em produção | Envio de e-mails                                   |
| `EMAIL_FROM`                            | Não            | Remetente dos e-mails                              |
| `NEXT_PUBLIC_APP_URL`                   | Só em produção | Base dos links de convite                          |

O [`.env.example`](.env.example) traz a lista completa, com comentários.

### Scripts

| Comando              | O que faz                                      |
| -------------------- | ---------------------------------------------- |
| `npm run dev`        | Inicia o servidor de desenvolvimento           |
| `npm run build`      | Gera o build de produção                       |
| `npm test`           | Roda os testes unitários                       |
| `npm run lint`       | Roda o ESLint                                  |
| `npm run typecheck`  | Gera os tipos das rotas e roda o `tsc`         |
| `npm run format`     | Formata o código com o Prettier                |
| `npm run db:migrate` | Cria e aplica uma migration em desenvolvimento |
| `npm run db:deploy`  | Aplica as migrations existentes                |
| `npm run db:seed`    | Recria o salão de demonstração                 |
| `npm run db:studio`  | Abre o Prisma Studio                           |

## Testes e qualidade

Os testes unitários cobrem permissões, limites de plano, datas e fusos, dinheiro, telefone, slugs,
rate limit, redirecionamento seguro e validações. O isolamento entre organizações e as constraints
do banco ainda não têm teste automatizado
([#13](https://github.com/PabloHoDev/crowslot-saas/issues/13)).

Todo Pull Request passa por formatação, lint, tipos, testes, build e varredura de segredos. Para
rodar as mesmas verificações localmente, exceto a de segredos:

```bash
npm run format:check && npm run lint && npm run typecheck && npm test && npm run build
```

## Roadmap

**Agora: agenda** ([marco v0.2.0](https://github.com/PabloHoDev/crowslot-saas/milestone/1))

- [x] Catálogo de serviços ([#4](https://github.com/PabloHoDev/crowslot-saas/issues/4))
- [ ] Visão do dia por profissional ([#5](https://github.com/PabloHoDev/crowslot-saas/issues/5))
- [ ] Criação de agendamento ([#6](https://github.com/PabloHoDev/crowslot-saas/issues/6))
- [ ] Mudança de status ([#7](https://github.com/PabloHoDev/crowslot-saas/issues/7))

**Depois**

- [ ] Testes de integração com PostgreSQL ([#13](https://github.com/PabloHoDev/crowslot-saas/issues/13))
- [ ] Assinaturas com Stripe ([#16](https://github.com/PabloHoDev/crowslot-saas/issues/16))
- [ ] Testes de ponta a ponta ([#22](https://github.com/PabloHoDev/crowslot-saas/issues/22))
- [ ] Deploy com preview e produção ([#23](https://github.com/PabloHoDev/crowslot-saas/issues/23))
- [ ] Taxa de ocupação no painel e exportação em CSV

## Contribuição

O projeto segue o fluxo de uma equipe de produto: issue, branch, Pull Request, CI e revisão. As
convenções estão no [CONTRIBUTING.md](CONTRIBUTING.md), e bugs e sugestões entram pelas
[issues](https://github.com/PabloHoDev/crowslot-saas/issues).

A licença ainda não foi definida ([#9](https://github.com/PabloHoDev/crowslot-saas/issues/9)). Até
lá, todos os direitos são reservados.

---

<div align="center">

Desenvolvido por [Pablo](https://github.com/PabloHoDev) · [Voltar ao topo](#crowslot)

</div>
