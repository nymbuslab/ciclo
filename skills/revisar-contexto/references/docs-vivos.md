# Documentos vivos e PROGRESSO.md

Regras usadas por `iniciar-sessao`, `salvar-contexto`, `concluir-tarefa` e `revisar-contexto`. Cada skill diz quais seções ler.

Cada uma das quatro skills guarda uma cópia idêntica deste arquivo em `references/docs-vivos.md`, porque o instalador `npx skills` só copia o que está dentro da pasta de cada skill. Ao editar uma cópia, atualizar as outras três.

Os comandos estão em sintaxe Bash (Git Bash no Windows). Em PowerShell, use o equivalente.

## Conteúdo

1. Papéis dos documentos
2. Vivos e históricos
3. Leitura econômica
4. Checagens de documento desatualizado
5. Matriz: o que mudou → o que revisar
6. Regras do PROGRESSO.md (seções por tipo, subtarefas, arquivo do Concluído)

---

## 1. Papéis dos documentos

| Documento | Papel | Tempo |
|---|---|---|
| `CLAUDE.md` / `AGENTS.md` | regras e contexto específicos do projeto: stack, comandos, padrões, decisões de arquitetura, índice de `docs/`. Nunca repete regra global | permanente |
| `PROGRESSO.md` | o que está em andamento, próximos passos e concluídos operacionais | presente |
| `ROADMAP.md` | direção, fases, prioridades e escopo planejado | futuro |
| `CHANGELOG.md` | marcos entregues com efeito observável, em linguagem do usuário final | passado |
| `README.md` | entrada operacional: setup, comandos, testes, visão rápida | permanente |
| `DEPLOY.md` | infraestrutura, env vars (só nomes), secrets, domínios, deploy | permanente |
| `PRD.md` | escopo de produto atual e fora de escopo | permanente |
| `docs/**`, `design/**` | documentação viva por área: arquitetura, fluxos, modelo de dados, UI | permanente |

Mínimo para continuidade: `CLAUDE.md` ou `AGENTS.md`, e `PROGRESSO.md`. Recomendados: `ROADMAP.md`, `CHANGELOG.md`, `README.md`, `DEPLOY.md`, `PRD.md`. `CLAUDE.md` e `AGENTS.md`: usar o da ferramenta em uso (Claude Code → `CLAUDE.md`, Codex → `AGENTS.md`); se os dois existirem e divergirem, sinalizar.

## 2. Vivos e históricos

Descobrir pela lista do git, nunca por memória:

```bash
git ls-files '*.md' '*.mdx' '*privacidade*.html'
```

- **Vivos** (ensinam o estado atual ou guiam a próxima tarefa): `CLAUDE.md`, `AGENTS.md`, `README.md`, `DEPLOY.md`, `PRD.md`, `ROADMAP.md`, `PROGRESSO.md`, `docs/**` exceto pastas históricas, `design/**`, documentação de LGPD e política de privacidade pública, manuais de instalação, `.env.example`.
- **Históricos** (registram o passado; não se corrige história): `CHANGELOG.md`, planos e artefatos de método (`docs/progresso/**`, `docs/sprintx/**`, `docs/manutencao/**`, `docs/relatorios/**`, `docs/superpowers/**`), specs e relatórios com data no nome, skills de terceiros versionadas no repositório.

Na dúvida, um documento com data no nome ou que descreve "o que foi feito" é histórico; um que descreve "como é" ou "como fazer" é vivo. Menção ao passado dentro de doc vivo pode ficar se estiver marcada como histórico ("removido em <data>").

## 3. Leitura econômica

| Arquivo | Até 250 linhas | Acima de 250 linhas |
|---|---|---|
| `PROGRESSO.md` | inteiro | `🔄 Em Andamento` inteira, a tabela-resumo e as tarefas P0/P1 de cada seção de `📋 Próximos Passos` (no formato antigo, os 10 primeiros itens), as últimas 20 linhas de `✅ Concluído`. `docs/progresso/` não se lê por padrão |
| `CLAUDE.md` / `AGENTS.md` | inteiro | seções de stack, env vars, estrutura, schema, integrações, padrões, regras de desenvolvimento, comandos, skills do projeto, Context7 e decisões de arquitetura |
| `ROADMAP.md` | inteiro | visão, objetivo atual, fases, prioridades P0/P1, fora de escopo, decisões de produto |
| `CHANGELOG.md` | não ler por padrão | quando precisar, só os últimos marcos: `tail -100 CHANGELOG.md` |
| demais docs vivos | inteiro | seções de estado, índice e as que tratam da área mudada |

Comandos baratos de estado:

```bash
git status --short
git log --oneline -5
git branch --show-current
git log -1 --format=%cd --date=short PROGRESSO.md
wc -l CLAUDE.md AGENTS.md PROGRESSO.md ROADMAP.md CHANGELOG.md README.md DEPLOY.md PRD.md 2>/dev/null
```

Fora de repositório git: seguir com os arquivos existentes e avisar que o histórico não pôde ser usado.

Não fazer por padrão: `git diff` completo, leitura de migrations, leitura de `.env` com valores, busca ampla sem termo concreto.

## 4. Checagens de documento desatualizado

Referência do estado real, nesta ordem de confiança: `PROGRESSO.md` (o mais recente) → `git log` e arquivos tocados → código (rota, função, tabela, comando, env var) → nomes das migrations. `README.md`, `ROADMAP.md` e textos longos em `docs/` costumam ficar para trás: nunca usá-los como verdade sem cruzar.

Para cada doc vivo:

1. **Frases de estado que envelhecem:** "estado atual", "onde estamos", "pendente", "falta", "ainda não", "em breve", "próximo passo", "conferido em", contagens (N testes, N funções, N clientes), "última migration". Se o PROGRESSO diz que aconteceu, o doc não pode dizer que falta.
2. **Resumo × texto completo:** quando `CLAUDE.md`/`AGENTS.md` resume e aponta para `docs/`, os dois dizem a mesma coisa.
3. **Nomes que mudaram:** rota, tela, componente, função, tabela, coluna, env var ou comando renomeado ou removido. Buscar o nome antigo em todos os vivos: `rg -n "<nome antigo>" $(git ls-files '*.md')`.
4. **Índices e mapas:** árvore de pastas e índice de docs do `CLAUDE.md`, lista de documentação do `README.md`. Arquivo novo sem entrada, entrada para arquivo apagado.
5. **Roadmap:** linha de trabalho entregue, cancelada ou criada refletida nas prioridades; item concluído não segue listado como prioridade.
6. **CLAUDE.md local:** só contexto do projeto, sem repetir regra global; env vars só com nome e descrição, nunca valor.
7. **Changelog:** marcos em linguagem observável, sem hash de commit, ID de migration ou lista de arquivos.

Divergência entre git e PROGRESSO (arquivo modificado sem item em andamento, commit de entrega sem registro) é **algo a confirmar**, não erro automático.

## 5. Matriz: o que mudou → o que revisar

| O que mudou | Revisar |
|---|---|
| comandos, testes, setup local, scripts de CI | `README.md` e doc de testes do projeto |
| deploy, host, domínio, env var, secret, webhook, infra | `DEPLOY.md`, `.env.example`, doc da integração |
| escopo de produto, promessa, público, plano comercial | `PRD.md`, `ROADMAP.md`; `CHANGELOG.md` se observável |
| feature planejada entregue, cancelada ou repriorizada | `ROADMAP.md`, estado atual do `README.md`, `PROGRESSO.md` |
| arquitetura, regra durável, convenção, stack | `CLAUDE.md`/`AGENTS.md` **e** o texto completo em `docs/` para onde ele aponta |
| modelo de dados, schema, migration, tabela, coluna | doc de modelo de dados, doc da feature, estado das migrations; LGPD se envolver dado pessoal |
| fluxo de usuário ou regra de negócio | doc da feature em `docs/**`; resumo no `CLAUDE.md` se for essencial |
| UI, layout, padrão visual, componente reutilizável | docs de design system e de UI em `design/**` ou `docs/**`, doc da tela |
| dado pessoal, finalidade, retenção, subprocessador, base legal, exclusão | documentação de LGPD do projeto e política de privacidade pública |

Os nomes exatos dos documentos variam por projeto: localizar pela lista do git (seção 2) e pelo índice do `CLAUDE.md`.

## 6. Regras do PROGRESSO.md

Três seções obrigatórias, nesta ordem, e uma opcional antes do Concluído:

```markdown
## 🔄 Em Andamento
## 📋 Próximos Passos
## 📌 Decisões registradas      ← opcional
## ✅ Concluído                 ← sempre a última
```

- **🔄 Em Andamento:** o que está sendo feito agora, escrito **antes** de começar. Vazia: `_(nada no momento)_`.
- **📋 Próximos Passos:** planejado e não iniciado, separado por tipo (6.1). Nunca contém item já concluído.
- **📌 Decisões registradas:** o que foi avaliado e decidido que **não vira tarefa** (estado esperado, risco aceito, ideia descartada), para não ser levantado de novo a cada revisão. Uma linha por decisão, com a data.
- **✅ Concluído:** ordem cronológica, mais recente por último, só os últimos 30 dias (6.3).

### 6.1 Próximos Passos por tipo

Os Próximos Passos têm **quatro seções fixas, nesta ordem**. O tipo responde "que trabalho é este?". A **frente** (módulo ou assunto: "Pagamentos", "Agente de impressão") vira etiqueta entre colchetes em cada tarefa.

| Seção | O que entra | Etiqueta |
|---|---|---|
| `### 🧪 Testes e conferências` | está pronto, falta conferir, homologar ou medir | `[Teste]` |
| `### 🐞 Correções` | existe e funciona errado, inclusive defeito visual ou de texto | `[Correção]` |
| `### ✨ Features e melhorias` | ainda não existe, ou funciona e vai evoluir | `[Feature]` |
| `### 🔧 Operação e manutenção` | nenhum dos três: chaves, dados, infraestrutura, dependências, documentação | `[Operação]` |

```markdown
## 📋 Próximos Passos

| Tipo | Abertas | Maior prioridade | Bloqueio principal |
|---|---|---|---|
| 🧪 Testes e conferências | 1 | P2 | falta impressora de rede |
| 🐞 Correções | 1 | P1 | nenhum |
| ✨ Features e melhorias | 1 | P1 | chave de produção do provedor |
| 🔧 Operação e manutenção | 0 | - | nenhum |

### 🧪 Testes e conferências

- [ ] **(P2) [Agente de impressão] Conferir a impressão por rede (TCP 9100)**
  - [ ] Imprimir numa térmica real
  - Parado: não há impressora de rede para testar

### 🐞 Correções

- [ ] **(P1) [Pedidos] Carrinho guardado mostra o preço antigo**
  - [ ] Refazer os preços ao abrir e avisar o que mudou

### ✨ Features e melhorias

- [ ] **(P1) [Pagamentos] Webhook do PIX com idempotência** → `docs/pagamentos.md`
  - Depende de: chave de produção do provedor

### 🔧 Operação e manutenção

_(nada no momento)_
```

- **Tarefa com mais de um tipo é dividida**, uma parte em cada seção, com `Depende de:` ligando as duas quando a ordem importa.
- **Teste que encontra defeito** abre item em 🐞 Correções. O defeito não fica escrito só dentro do item de teste.
- **Correção ou feature pronta e ainda não conferida** sai da seção dela, vai para Concluído e abre a conferência em 🧪 Testes.
- **Na dúvida:** o combinado não está sendo cumprido → correção; está sendo cumprido e se quer mais → feature; o código está pronto e falta ver funcionando → teste.
- **As quatro seções existem sempre**, mesmo vazias, com `_(nada no momento)_`.
- **Tabela-resumo** no topo: uma linha por tipo, com o número de tarefas abertas, a maior prioridade e o bloqueio principal (ou "nenhum"). Atualizar sempre que uma tarefa abre, fecha ou muda de prioridade. Projeto com até ~5 tarefas abertas pode dispensá-la.
- **Ordem dentro da seção:** de P0 a P3; na mesma prioridade, tarefas da mesma frente juntas.
- **Tarefa:** a primeira linha leva a prioridade `(P0)` a `(P3)`, a frente e o título, em negrito. Embaixo, indentado com dois espaços:
  - `- [ ]` uma por **subtarefa**: etapa que dá para marcar como feita;
  - `- Parado:` o motivo, quando há empecilho;
  - `- Depende de:` outra tarefa ou algo externo;
  - explicação longa (mais de 3 linhas) vai para o doc da feature, com link; o item não vira parágrafo.
- **Em Andamento** leva as duas etiquetas: `- [ ] [Correção] [Pedidos] ...`.

### 6.2 Fechar subtarefa e tarefa

- **Subtarefa concluída:** marcar `[x]` no lugar e registrar uma linha em ✅ Concluído com as etiquetas de tipo e frente.
- **Tarefa concluída** (todas as subtarefas `[x]`, ou sem subtarefas): sair de Próximos Passos com uma linha própria em ✅ Concluído e atualizar a tabela-resumo.
- Formato da linha em Concluído, com tipo e frente entre colchetes no início:

  ```markdown
  - [x] [Teste] [Agente de impressão] <descrição observável> — YYYY-MM-DD
  - [x] [Feature] [Pagamentos] <descrição observável> — YYYY-MM-DD (build OK, UI não validada)
  ```

### 6.3 Arquivo do Concluído

O `PROGRESSO.md` guarda em ✅ Concluído só os itens dos **últimos 30 dias**. Os mais antigos vão para `docs/progresso/concluido-AAAA-TN.md`, um arquivo por trimestre (T1 = jan a mar, T2 = abr a jun, T3 = jul a set, T4 = out a dez), em ordem cronológica. Esses arquivos são **históricos** (seção 2): não se corrige o texto deles e não são lidos por padrão.

- Logo abaixo do `## ✅ Concluído`, uma linha aponta para o arquivo: `> Itens com mais de 30 dias: [docs/progresso/](docs/progresso/).`
- Quem move é a `concluir-tarefa`, no mesmo preview do fechamento, quando há item com mais de 30 dias.
- Cabeçalho do arquivo trimestral: `# Concluído — <T> de <AAAA>` e a linha `> Arquivo histórico do PROGRESSO.md. Não editar o texto dos itens.`

### 6.4 PROGRESSO no formato antigo

São antigos: Próximos Passos em lista solta, Próximos Passos **agrupados por frente** (um `###` por módulo) e Concluído acima de 30 dias. A `iniciar-sessao` avisa em uma linha e a `revisar-contexto` propõe a reorganização. As outras skills continuam funcionando no formato que encontrarem e não misturam os dois.

A migração **só move texto, nunca apaga**: distribui as tarefas nas quatro seções da 6.1, com a frente como etiqueta; divide a tarefa que mistura tipos; quebra os parágrafos em subtarefas e linhas `Parado:`/`Depende de:`; leva as notas que não são tarefa para 📌 Decisões registradas e o que já terminou para Concluído; arquiva o Concluído antigo por trimestre. Item já concluído mantém a etiqueta que tinha. No fim, conferir que toda tarefa aberta do arquivo anterior está no novo ou foi concluída com registro. Sempre com preview e aprovação.

### 6.5 Fechar uma etapa é abrir a seguinte

Ao mover um item para Concluído, cada coisa que ele deixou em aberto vira tarefa ou subtarefa em Próximos Passos, **na seção do tipo certo e com a etiqueta da frente** (falta conferir → Testes; defeito → Correções; etapa seguinte → Features):

- etapa seguinte de trabalho em partes ("2/4" implica 3/4 e 4/4);
- frases como "próxima fase", "falta", "fica para depois", "adiado";
- o que não deu para validar (ambiente indisponível, fluxo não visto rodando, teste não escrito);
- decisão levantada e não resolvida;
- limpeza ou refatoração que a tarefa tornou possível e não fez.

Cada item novo é entendível por quem abre o projeto daqui a um mês, sem ler o concluído, e diz **por que está parado** quando houver empecilho. Citar a continuação dentro do item concluído não é registro: pode ficar como contexto, mas o item em Próximos Passos é aberto mesmo assim. Se não houver desdobramento, dizer isso explicitamente. Linha de trabalho grande (feature em fases) também pede entrada no `ROADMAP.md`.

Antes de abrir item, conferir se já existe equivalente em Próximos Passos; desdobramento de uma tarefa aberta entra como subtarefa dela.

### 6.6 Template mínimo

```markdown
# Progresso do Projeto

> Detalhes de implementação ficam em `CLAUDE.md`/`AGENTS.md`. Aqui entram apenas etapas.
> Formato: Próximos Passos em quatro seções por tipo, com a frente entre colchetes. Em Andamento e Concluído levam `[Tipo] [Frente]`.

## 🔄 Em Andamento

_(nada no momento)_

## 📋 Próximos Passos

### 🧪 Testes e conferências

_(nada no momento)_

### 🐞 Correções

_(nada no momento)_

### ✨ Features e melhorias

- [ ] **(P0) [<Frente>] <primeira tarefa>**

### 🔧 Operação e manutenção

_(nada no momento)_

## ✅ Concluído

> Itens com mais de 30 dias: [docs/progresso/](docs/progresso/).

_(nada ainda)_
```
