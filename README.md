# FinTrack — Gerenciador de Gastos Pessoais

## O Problema

Muitas pessoas no Brasil não têm controle sobre seus gastos mensais, levando a endividamento e estresse financeiro. Pesquisas do SPC mostram que mais de 60% dos brasileiros não fazem controle detalhado de despesas. A falta de visibilidade sobre para onde o dinheiro vai impede o planejamento financeiro e a construção de uma reserva de emergência.

## A Solução

O **FinTrack** é uma aplicação web multi-usuário que permite registrar, categorizar, orçar e visualizar gastos pessoais com gráficos claros e alertas de limite. Cada usuário tem sua própria conta com dados completamente isolados, podendo acompanhar seus gastos diários, definir orçamentos por categoria e estabelecer metas de economia mensal.

## Público-Alvo

Jovens adultos e famílias que querem organizar finanças pessoais de forma simples, visual e acessível.

## Funcionalidades Principais

- **Autenticação multi-usuário** — registro e login com senhas seguras (bcrypt)
- **CRUD de gastos** — registrar, listar com filtros, editar e remover gastos
- **Categorias personalizadas** — criar, editar e remover categorias com cor e ícone
- **Orçamentos mensais** — definir limites por categoria com indicadores visuais (verde/amarelo/vermelho)
- **Metas de economia** — acompanhar progresso mensal
- **Dashboard interativo** — cards de resumo, gráfico de pizza por categoria, gráfico de linha temporal (30 dias), gastos recentes
- **Exportação** — download de dados em CSV e JSON
- **Dark mode** — toggle no header, respeita preferência do sistema
- **Responsivo** — layout mobile-first que funciona em qualquer dispositivo

## Stack Tecnológica

| Camada          | Tecnologia                                            |
| --------------- | ----------------------------------------------------- |
| Framework       | Next.js 16 (App Router, TypeScript strict)            |
| Estilização     | Tailwind CSS 4                                        |
| Componentes UI  | **shadcn/ui** (Radix UI primitives)                   |
| Banco de Dados  | SQLite + Drizzle ORM                                  |
| Autenticação    | Auth.js v5 (NextAuth) — JWT strategy                  |
| Validação       | Zod v4                                                |
| Gráficos        | Recharts                                              |
| Testes          | Vitest + Testing Library                              |
| Linting         | ESLint (next/core-web-vitals + typescript) + Prettier |
| Package Manager | pnpm                                                  |

- Porque eu escolhi o SQLite ao invés de um banco em PostgreSQL?

  O SQLite tem como uma das características principais ser um banco de dados embutido e não cliente-servidor, logo deixa a arquitetura da aplicação muito mais simples, rápida e barata, eliminando a dor de cabeça de configurar e manter um servidor dedicado rodando 24 horas por dia. Como os dados ficam armazenados em um único arquivo local colado na aplicação, a latência de rede é reduzida a zero, o que garante uma velocidade absurda no desenvolvimento.

## Instalação

### Pré-requisitos

- Node.js 20+
- pnpm 9+

### Passo a passo

```bash
# 1. Clone o repositório
git clone <url-do-repositorio>
cd fintrack

# 2. Instale as dependências
pnpm install

# 3. Configure o ambiente
cp .env.example .env
# Edite o .env e defina AUTH_SECRET (gere com: npx auth secret)

# 4. Crie o banco de dados
mkdir -p data
pnpm db:push

# 5. Inicie o servidor de desenvolvimento
pnpm dev
```

Acesse [http://localhost:3000](http://localhost:3000) para usar a aplicação.

## Scripts Disponíveis

| Comando          | Descrição                    |
| ---------------- | ---------------------------- |
| `pnpm dev`       | Servidor de desenvolvimento  |
| `pnpm build`     | Build de produção            |
| `pnpm start`     | Iniciar servidor de produção |
| `pnpm test`      | Rodar testes unitários       |
| `pnpm lint`      | Verificar linting            |
| `pnpm lint:fix`  | Corrigir problemas de lint   |
| `pnpm format`    | Formatar código com Prettier |
| `pnpm typecheck` | Verificar tipos TypeScript   |
| `pnpm db:push`   | Aplicar schema no banco      |
| `pnpm db:studio` | Abrir Drizzle Studio         |

## Testes

```bash
pnpm test
```

Os testes unitários cobrem a lógica de negócio pura:

- Formatação de moeda (centavos ↔ reais)
- Cálculo de uso de orçamento
- Agregação por categoria e por dia
- Validação de input de gastos

## Lint

```bash
pnpm lint
```

## Versão

**1.0.0 (MVP)**

## Autor

<div align="center">

### João Gabriel R. Rocha

**Fullstack Developer**

[![GitHub](https://img.shields.io/badge/GitHub-joaogabrieldev-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/joaogabrieldev)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-João_Gabriel-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/joaogabrielrocha)

</div>

---

## Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.
# Cenários de Teste da API de Despesas — FinTrack

---

## 1. Cenário favorável — cadastro de despesa com sucesso

**Objetivo:** verificar se uma despesa válida é cadastrada corretamente.

**Endpoint:**

```http
POST /api/expenses
```

**Pré-condição:** usuário autenticado.

**Dados enviados:**

```json
{
  "amount": 15000,
  "description": "Compra no mercado",
  "categoryId": null,
  "date": "2026-10-28T12:00:00.000Z"
}
```

> O valor `15000` representa **R$ 150,00**, pois o sistema armazena os valores em centavos.

**Resultado esperado:**

```http
201 Created
```

**Resposta esperada:**

```json
{
  "id": "identificador-gerado"
}
```

**Comportamento esperado:** a despesa é validada e salva no banco de dados.

---

## 2. Cenário desfavorável — dados inválidos

**Objetivo:** verificar se a API rejeita uma despesa com dados incorretos.

**Endpoint:**

```http
POST /api/expenses
```

**Pré-condição:** usuário autenticado.

**Dados enviados:**

```json
{
  "amount": -100,
  "description": "",
  "categoryId": null,
  "date": "data-invalida"
}
```

**Resultado esperado:**

```http
400 Bad Request
```

**Resposta esperada:**

```json
{
  "error": "Dados inválidos",
  "details": "informações sobre os campos inválidos"
}
```

> O campo `details` contém as informações específicas dos campos que falharam na validação.

**Comportamento esperado:** a despesa não é cadastrada e não é realizada uma inserção no banco de dados.

---

## 3. Cenário desfavorável — usuário não autenticado

**Objetivo:** verificar se a API impede que uma pessoa sem login cadastre uma despesa.

**Endpoint:**

```http
POST /api/expenses
```

**Pré-condição:** não enviar uma sessão ou autenticação válida.

**Dados enviados:**

```json
{
  "amount": 15000,
  "description": "Compra no mercado",
  "categoryId": null,
  "date": "2026-10-28T12:00:00.000Z"
}
```

**Resultado esperado:**

```http
401 Unauthorized
```

**Resposta esperada:**

```json
{
  "error": "Não autorizado"
}
```

**Comportamento esperado:** a API encerra a requisição antes da validação dos dados e não executa `db.insert`.

---

## 4. Cenário desfavorável — erro interno no servidor

**Objetivo:** verificar se a API trata uma falha inesperada sem expor detalhes técnicos ao usuário.

**Endpoint:**

```http
POST /api/expenses
```

**Pré-condições:**

- usuário autenticado;
- dados válidos;
- falha no banco de dados simulada de forma controlada no ambiente de testes.

**Dados enviados:**

```json
{
  "amount": 15000,
  "description": "Compra no mercado",
  "categoryId": null,
  "date": "2026-10-28T12:00:00.000Z"
}
```

**Resultado esperado:**

```http
500 Internal Server Error
```

**Resposta esperada em produção:**

```json
{
  "error": "Erro interno do servidor"
}
```

**Comportamento esperado:** o erro é registrado no servidor, mas os detalhes técnicos não são exibidos para o usuário.

---

## Resumo dos cenários

| Cenário | Condição | Status esperado |
|---|---|---:|
| Cadastro válido | Usuário autenticado e dados corretos | `201` |
| Dados inválidos | Valor, descrição ou data incorretos | `400` |
| Sem autenticação | Usuário não possui sessão válida | `401` |
| Erro interno | Falha controlada no banco ou no servidor | `500` |

