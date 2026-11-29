# Sistema de Cadastro de Academia — A3 (UNISUL)

Projeto prático desenvolvido para a Unidade Curricular de **Garantia e Qualidade de Software (GQS)** da UNISUL, sob orientação dos professores **Jorge Werner** e **Armando Cardoso Ribas**.

O objetivo do projeto é aplicar os conceitos de Garantia da Qualidade de Software na prática, implementando regras de negócio em TypeScript, testes unitários com Jest cobrindo cenários válidos, inválidos e de fronteira com cobertura global superior a 75%, análise estática automatizada (ESLint + `tsc --noEmit`) e Quality Gate via Integração Contínua (CI no GitHub Actions).

---

## 1. Problema Atendido e Contexto

O gerenciamento manual ou desarticulado de academias gera inconsistências de dados cadastrais, liberação indevida de fichas de treino para alunos inativos, inadimplência e perda de histórico físico.

O **Sistema de Cadastro de Academia** resolve esse problema centralizando a administração do fluxo operacional em memória, garantindo:
- Validação rígida de documentos de identificação (CPF único com 11 dígitos) e unicidade de IDs em todos os serviços;
- Vinculação obrigatória de rotinas de treino apenas a alunos devidamente cadastrados e com matrícula ativa;
- Controle rigoroso de integridade financeira, adimplência e quitação de mensalidades;
- Registro e monitoramento do histórico de atividades físicas executadas pelos membros.

---

## 2. Usuários e Atores do Sistema

- **Recepcionista:** Realiza o cadastro e atualização de dados dos membros, consultas por CPF/ID, controle de status de matrícula e cobrança/confirmação de mensalidades.
- **Instrutor / Personal Trainer:** Cadastra, planeja e vincula treinos específicos aos alunos ativos, além de acompanhar o histórico de atividades e o tempo de exercício realizado.
- **Gestor da Academia:** Acompanha relatórios de membros adimplentes/inadimplentes e monitora a utilização geral do sistema.

---

## 3. Tecnologias Escolhidas

- **Linguagem & Plataforma:** Node.js v20+ e TypeScript (`^5.3.3`) para tipagem estática forte e segurança em tempo de desenvolvimento.
- **Framework de Testes & Cobertura:** [Jest](https://jestjs.io/) (`^29.7.0`) e `ts-jest` com escopo explícito de cobertura (`collectCoverageFrom`) e Quality Gate global mínimo de `75%` em todas as métricas (`statements`, `branches`, `functions` e `lines`).
- **Análise Estática:** ESLint (`^10.15.0`, flat config em `eslint.config.js`) com `@typescript-eslint/parser` e `@typescript-eslint/eslint-plugin` (regras `recommended`) + verificação de tipos com `tsc --noEmit`.
- **Integração Contínua (CI) e Quality Gate:** [GitHub Actions](https://github.com/features/actions) (`.github/workflows/ci.yml`) executando instalação limpa (`npm ci`), análise estática (`npm run lint` e `npx tsc --noEmit`) e testes com verificação obrigatória de cobertura (`npm run test:coverage`) a cada `push` e `pull_request` na branch `main`.

---

## 4. Requisitos do Sistema e Contratos de Integridade

### 4.1 Requisitos Funcionais (RF)
- **RF01 - Cadastro e Gestão de Membros (`MembroService`):** Cadastro com validação de dados obrigatórios (nome com mínimo de 3 caracteres, CPF único com 11 dígitos numéricos, ID único), consulta por ID ou CPF, listagem geral e ativação/desativação de matrícula.
- **RF02 - Gestão de Treinos e Vínculo (`TreinoService`):** Vinculação de fichas de treino com validação estrita de ID único, membro existente e com matrícula ativa, campos `tipo` e `descricao` obrigatórios e duração entre 15 e 180 minutos.
- **RF03 - Gestão de Pagamentos e Adimplência (`PagamentoService`):** Registro de pagamentos com ID único, validação de membro existente, contrato financeiro estrito (`typeof valor === 'number' && Number.isFinite(valor) && valor > 0`), confirmação de mensalidades pendentes e verificação de adimplência do aluno.
- **RF04 - Histórico de Atividades Físicas (`AtividadeService`):** Registro de atividades realizadas por membros ativos com ID único, descrição obrigatória, duração entre 5 e 240 minutos, consulta por ID (`consultarPorId`), consulta por membro e cálculo consolidado do tempo total exercitado.

### 4.2 Requisitos de Qualidade Prioritários (RNF)
- **Confiabilidade:** Nenhuma regra de negócio deve ser violada; entradas inválidas ou duplicidades lançam exceções tratáveis e impedem mutação de estado inconsistente.
- **Manutenibilidade:** Código modularizado em serviços independentes (`src/services/`), injeção de dependência, análise estática padronizada via ESLint/TypeScript e alta cobertura de testes unitários automatizados.
- **Segurança e Integridade:** Bloqueio de duplicidade de CPF, garantia de unicidade de IDs em memória em todos os 4 serviços e integridade referencial entre membros e seus treinos, pagamentos e históricos.
- **Usabilidade:** Métodos com assinaturas semânticas e script de demonstração claro via terminal.

### 4.3 Política de Unicidade de IDs em Memória (Todos os 4 Serviços)

Para prevenir colisões silenciosas quando IDs são informados manualmente ou gerados automaticamente, **todos os 4 serviços de domínio** aplicam a mesma política determinística de unicidade em memória:

1. **ID informado manualmente:** antes de persistir o registro, o serviço consulta se o ID já existe em memória; caso já esteja ocupado, a operação é bloqueada com lançamento de exceção.
2. **ID gerado automaticamente:** quando nenhum ID é fornecido, o contador incremental (`nextId`) avança em laço (`while`) enquanto `String(this.nextId)` colidir com algum ID já cadastrado manualmente, atribuindo o próximo valor livre sem colisão.

| Serviço | Método de Consulta por ID | Erro Lançado em ID Duplicado | Referência |
| :--- | :--- | :--- | :--- |
| `MembroService` (`src/services/membroService.ts`) | `consultarPorId(id)` | `"Ja existe um membro cadastrado com este ID"` | Issue #2 |
| `TreinoService` (`src/services/treinoService.ts`) | `consultarTreinoPorId(id)` / `consultarPorId(id)` | `"Ja existe um treino cadastrado com este ID"` | Issue #2 |
| `PagamentoService` (`src/services/pagamentoService.ts`) | `consultarPagamentoPorId(id)` / `consultarPorId(id)` | `"Ja existe um pagamento cadastrado com este ID"` | Issue #2 |
| `AtividadeService` (`src/services/atividadeService.ts`) | `consultarPorId(id)` | `"ID de atividade ja existente"` | Issues #2 e #5 |

> **Nota (Correção da Issue #5):** No `AtividadeService`, foi corrigido o comportamento anterior que permitia colisão entre IDs manuais (ex.: `"1"`) e o contador automático `nextId`, adicionando `consultarPorId(id)`, bloqueio de ID duplicado e testes unitários de regressão dedicados em `tests/atividade.test.ts`.

### 4.4 Contrato de Validação Financeira (`PagamentoService`)

O método `PagamentoService.registrarPagamento` impõe um contrato estrito para o campo `valor`, garantindo que apenas valores monetários válidos sejam aceitos:

```ts
typeof valor === 'number' && Number.isFinite(valor) && valor > 0
```

- **Aceitos:** números finitos estritamente positivos (ex.: `0.01`, `99.9`, `150`).
- **Rejeitados:** `0`, valores negativos (ex.: `-50`), `NaN`, `Infinity`, `-Infinity`, `null`, `undefined` e tipos não numéricos (ex.: strings numéricas ou objetos), lançando `Error("Valor do pagamento deve ser um numero positivo e finito")`.

---

## 5. Especificação do Fluxo Principal Executável

O fluxo principal demonstrado no console (`src/index.ts`) executa o ciclo fundamental exigido na **Issue #1**:
1. Cadastro de um membro válido no `MembroService`.
2. Consulta do membro cadastrado por ID e por CPF.
3. Cadastro de uma ficha de treino vinculada ao membro no `TreinoService`.
4. Consulta e exibição de todos os treinos do aluno.

### Critérios de Aceitação (Dado / Quando / Então)

#### Cenário 1: Cadastro e Vínculo de Treino com Sucesso (Cenário Válido)
- **Dado** que o recepcionista informa um membro com nome `"Carlos Silva"` e CPF `"123.456.789-01"` válido e ativo;
- **Quando** o instrutor cadastra um treino do tipo `"Musculação"` com duração de `60` minutos associado a este membro;
- **Então** o treino é salvo com sucesso e listado na consulta do membro.

#### Cenário 2: Tentativa de Vincular Treino a Membro Inexistente (Cenário Inválido)
- **Dado** que um instrutor tenta registrar um treino informando um `idMembro` não cadastrado;
- **Quando** o método `cadastrarTreino` é executado;
- **Então** o sistema rejeita a operação e lança o erro `"Regra violada: Membro não encontrado para vincular o treino"`.

#### Cenário 3: Tentativa de Vincular Treino a Membro Inativo (Cenário Inválido)
- **Dado** que o membro existe no sistema, mas sua matrícula está com status `ativo: false`;
- **Quando** o instrutor tenta cadastrar um treino para este membro;
- **Então** o sistema bloqueia o registro e lança o erro `"Regra violada: Não é permitido vincular treino a membro inativo"`.

#### Cenário 4: Limites de Duração de Treino Inválidos (Cenário Inválido)
- **Dado** um membro ativo cadastrado;
- **Quando** o treino possui duração inferior a 15 minutos (ex: 14 min) ou superior a 180 minutos (ex: 181 min);
- **Então** o sistema bloqueia o treino e lança o erro `"Regra violada: Duração do treino deve ser entre 15 e 180 minutos"`.

---

## 6. Qualidade de Código: Escopo de Cobertura, Análise Estática e Quality Gate

### 6.1 Escopo de Cobertura (`jest.config.js`)

Para evitar medições distorcidas (que contabilizem apenas arquivos importados pelos testes ou penalizem artefatos sem código executável), o arquivo `jest.config.js` define explicitamente o escopo de coleta de cobertura:

```js
collectCoverageFrom: [
  'src/**/*.ts',
  '!src/index.ts',
  '!src/types/**'
],
coverageThreshold: {
  global: {
    branches: 75,
    functions: 75,
    lines: 75,
    statements: 75
  }
}
```

**Justificativa técnica das exclusões:**
- **`!src/types/**`:** Contém exclusivamente interfaces e definições de tipos TypeScript (`src/types/models.ts`), que são apagadas durante a compilação e não possuem instruções executáveis em *runtime*.
- **`!src/index.ts`:** Corresponde apenas ao script CLI de demonstração do fluxo principal via terminal (`npm start`), atuando como ponto de entrada de apresentação sem regras de negócio adicionais fora dos serviços cobertos em `src/services/**`.

### 6.2 Análise Estática e Quality Gate

A garantia contínua de qualidade é composta por três barreiras automatizadas executadas localmente e no CI:

1. **ESLint (`eslint.config.js`):** Configurado no padrão *flat config* para analisar todos os arquivos TypeScript em `src/**/*.ts` e `tests/**/*.ts` usando `@typescript-eslint/parser` e o conjunto de regras `recommended` do `@typescript-eslint/eslint-plugin` (ignorando `dist/**`, `node_modules/**` e `coverage/**`). Executado via `npm run lint` (`eslint src/ tests/`).
2. **Verificação de Tipos TypeScript (`npx tsc --noEmit`):** Valida toda a tipagem estática do projeto usando o `tsconfig.json` sem emitir arquivos em disco, impedindo regressões de contrato e tipos incompatíveis.
3. **Pipeline CI e Quality Gate (`.github/workflows/ci.yml`):** Executado automaticamente no GitHub Actions (`ubuntu-latest`, Node.js 20 com cache `npm`) a cada `push` e `pull_request` na branch `main`:
   - `npm ci` — instalação limpa e reproduzível conforme o `package-lock.json`;
   - `npm run lint` — barra imediatamente qualquer erro de análise estática do ESLint;
   - `npx tsc --noEmit` — barra qualquer erro de compilação/tipagem TypeScript;
   - `npm run test:coverage` — executa toda a suíte Jest e reprova o pipeline caso qualquer teste falhe ou a cobertura global fique abaixo de **75%** em `statements`, `branches`, `functions` ou `lines`.

### 6.3 Evidências Reais de Testes e Cobertura

Resultado medido na execução completa do Quality Gate (`npm run lint`, `npx tsc --noEmit` e `npm run test:coverage`):

- **ESLint (`npm run lint`):** 0 erros, 0 avisos
- **TypeScript (`npx tsc --noEmit`):** 0 erros
- **Suítes de Teste:** `4 passed, 4 total`
- **Testes Unitários:** `73 passed, 73 total`

| Arquivo | % Statements | % Branches | % Functions | % Lines | Linhas Não Cobertas |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `atividadeService.ts` | 100% | 95.23% | 100% | 100% | 13 |
| `membroService.ts` | 97.36% | 96.42% | 100% | 100% | 58 |
| `pagamentoService.ts` | 100% | 100% | 100% | 100% | — |
| `treinoService.ts` | 85.29% | 91.66% | 66.66% | 87.09% | 17, 44, 81-85 |
| **Total (`All files`)** | **95.71%** | **96.00%** | **91.89%** | **96.85%** | — |

---

## 7. Como Executar o Projeto

### Pré-requisitos
- [Node.js](https://nodejs.org/) versão 20 ou superior (compatível com v18+).
- `npm` instalado.

### 1. Instalar as dependências (modo limpo / CI)
```bash
npm ci
```

### 2. Executar o fluxo principal de demonstração
```bash
npm start
```

### 3. Executar análise estática (ESLint + verificação de tipos)
```bash
npm run lint
npx tsc --noEmit
```

### 4. Executar os testes unitários
```bash
npm test
```

### 5. Executar os testes com relatório de cobertura (Quality Gate >= 75%)
```bash
npm run test:coverage
```

---

## 8. Estrutura do Repositório e Licença

```text
├── .github/
│   └── workflows/
│       └── ci.yml               # Pipeline GitHub Actions (CI + Quality Gate)
├── src/
│   ├── services/
│   │   ├── atividadeService.ts  # Módulo de Histórico de Atividades
│   │   ├── membroService.ts     # Módulo de Cadastro e Consulta de Membros
│   │   ├── pagamentoService.ts  # Módulo de Gestão de Pagamentos
│   │   └── treinoService.ts     # Módulo de Gestão e Vínculo de Treinos
│   ├── types/
│   │   └── models.ts            # Interfaces e modelos de dados
│   └── index.ts                 # Fluxo Principal Executável de Demonstração
├── tests/
│   ├── atividade.test.ts        # Testes unitários de Histórico de Atividades
│   ├── membro.test.ts           # Testes unitários de Membros
│   ├── pagamento.test.ts        # Testes unitários de Pagamentos
│   └── treino.test.ts           # Testes unitários de Treinos
├── eslint.config.js             # Configuração flat config do ESLint + TypeScript
├── jest.config.js               # Configuração do Jest (collectCoverageFrom + >= 75%)
├── tsconfig.json                # Configuração do compilador TypeScript
├── package.json                 # Scripts e dependências do projeto
├── package-lock.json            # Lockfile determinístico (usado pelo npm ci)
├── LICENSE                      # Licença MIT
└── README.md                    # Documentação do projeto
```

- **Licença:** Este projeto está sob a [Licença MIT](./LICENSE).
- **Convenção de Commits:** Utiliza o padrão *Conventional Commits* (`feat`, `test`, `fix`, `docs`, `ci`, `chore`).

---

## 9. Tabela de Responsabilidades da Equipe (Item 2.9)

A distribuição das tarefas de implementação de código e criação dos testes unitários seguiu o planejamento da disciplina:

| Aluno | Usuário GitHub | Matrícula / RA | Papel | Funcionalidade | Link do Arquivo de Teste |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **Jefherson Luiz da Silva** | [@jefheee](https://github.com/jefheee) | 10725114819 | Líder & Dev | Configuração inicial TS/Jest, Módulo de Membros, Quality Gate e Documentação Final | [tests/membro.test.ts](./tests/membro.test.ts) |
| **Gabriel Carlos Seemann Grando** | [@eugabrielgrando](https://github.com/eugabrielgrando) | 10725118226 | Arquiteto & Dev | Módulo de Treinos, Regra de Vínculo e Fluxo Principal Executável | [tests/treino.test.ts](./tests/treino.test.ts) |
| **Maicon Lodetti** | [@maiconlr](https://github.com/maiconlr) | 1072511629 | QA & Dev | Módulo de Pagamentos, Gestão Financeira e Verificação de Adimplência | [tests/pagamento.test.ts](./tests/pagamento.test.ts) |
| **Mauricio Garcia** | [@eugarcias](https://github.com/eugarcias) | 11725117614 | DevOps & Dev | Módulo de Histórico de Atividades Físicas e Pipeline CI (GitHub Actions) | [tests/atividade.test.ts](./tests/atividade.test.ts) |

---

## 10. Plano de Testes e Cronograma

### 10.1 Estratégia de Testes
- **Testes Unitários:** Implementados com Jest e padrão AAA (Arrange, Act, Assert), cobrindo cada serviço isoladamente em cenários válidos, inválidos, de regressão e condições de fronteira (**73 testes passando**).
- **Cobertura de Código:** Meta mínima estabelecida em 75% via `coverageThreshold` global, atingindo **95,71% Statements**, **96,00% Branches**, **91,89% Functions** e **96,85% Lines**.
- **Análise Estática e Quality Gate:** ESLint (`@typescript-eslint/recommended`) + verificação de tipos (`tsc --noEmit`) + cobertura Jest integrados no workflow CI.
- **Integração Contínua (CI):** Execução automatizada em container Ubuntu (`ubuntu-latest`, Node.js 20) a cada `push` e `pull_request` na branch `main`.

### 10.2 Cronograma Geral de Entregas (Outubro a Dezembro de 2026)
- **09/10/2026 a 23/10/2026:** Definição do tema, repositório e planejamento inicial (Concluído).
- **24/10/2026 a 06/11/2026:** Implementação do fluxo principal, módulos dos 4 integrantes, testes unitários, pipeline CI e fechamento da Issue #1 (Concluído).
- **07/11/2026 a 29/11/2026:** Resolução das Issues #2, #3, #4 e #5 — unicidade de IDs em todos os 4 serviços, contrato numérico financeiro estrito, escopo explícito de cobertura (`collectCoverageFrom`), integração da análise estática (ESLint + `tsc --noEmit`) e Quality Gate no GitHub Actions, e atualização da documentação final (Concluído).
- **30/11/2026 a 02/12/2026:** Elaboração do relatório escrito final (modelo TCC UNISUL), preparação dos slides de apresentação e entrega final no Ulife.
- **04/12/2026:** Apresentação e socialização da A3.
