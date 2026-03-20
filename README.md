# Caderno Temático: Spec-Driven Development

> **A Nova Arquitetura de Engenharia de Software na Era dos Agentes de IA**

---

## 1. Contexto e Objetivos

### Contexto

Com a ascensão de agentes de IA como GitHub Copilot, Cursor, Claude Code e outros, a engenharia de software está passando por uma transformação estrutural. O **Spec-Driven Development (SDD)** emerge como a metodologia que responde à pergunta: *"Como trabalhar com IA de forma que ela produza o que você realmente precisa?"*

A abordagem coloca a **especificação técnica** — e não o código — como o artefato central do desenvolvimento. Em vez de escrever código e depois documentar, você escreve a spec primeiro, e a IA executa a implementação a partir dela.

### Objetivos de Estudo

| # | Objetivo | Métrica de Sucesso |
|---|----------|--------------------|
| 1 | Dominar o fluxo Spec → Plan → Implement com agentes de IA | Conseguir refinar uma feature complexa sem ambiguidades |
| 2 | Aprender a escrever specs técnicas de alta qualidade | Ter specs que a IA implementa sem pedir esclarecimentos |
| 3 | Manter documentação viva e sincronizada com o código | Repositório com docs sempre atualizados após cada ciclo |
| 4 | Desenvolver prompts reutilizáveis para refinamento técnico | Biblioteca pessoal de prompts validados |
| 5 | Tornar-me expert em extrair o máximo de agentes de IA | Reduzir retrabalho e aumentar velocidade de entrega |

---

## 2. Curadoria de Fontes

### Fontes Selecionadas e Analisadas no NotebookLM

**Fonte 1 — Documentação Oficial do Claude Code**
- Link: [https://code.claude.com/docs](https://code.claude.com/docs)
- Relevância: Referência primária para entender como o agente interpreta specs, usa CLAUDE.md e executa planos no fluxo spec → código.

**Fonte 2 — Spec-Driven Development: Spec Kit (Microsoft Developer Blog)**
- Link: [https://developer.microsoft.com/blog/spec-driven-development-spec-kit](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)
- Relevância: Visão da Microsoft sobre SDD, apresentando o Spec Kit como framework para estruturar especificações técnicas em projetos de software modernos.

**Fonte 3 — Spec Kit (GitHub Oficial)**
- Link: [https://github.com/github/spec-kit](https://github.com/github/spec-kit)
- Relevância: Repositório oficial do Spec Kit com templates, exemplos práticos e estrutura de spec reutilizável. Referência direta para aplicar SDD no dia a dia.

**Fonte 4 — SDD: Desenvolvendo Software a partir de Especificações Claras (DIO)**
- Link: [https://www.dio.me/articles/spec-driven-development-sdd-desenvolvendo-software-a-partir-de-especificacoes-claras-a92697e969ba](https://www.dio.me/articles/spec-driven-development-sdd-desenvolvendo-software-a-partir-de-especificacoes-claras-a92697e969ba)
- Relevância: Artigo em português que contextualiza SDD para o ecossistema brasileiro, com exemplos e explicações acessíveis sobre especificações claras.

**Fonte 5 — Using Spec-Driven Development with Claude Code (Medium)**
- Link: [https://heeki.medium.com/using-spec-driven-development-with-claude-code-4a1ebe5d9f29](https://heeki.medium.com/using-spec-driven-development-with-claude-code-4a1ebe5d9f29)
- Relevância: Relato prático de uso de SDD com Claude Code, combinando as duas ferramentas centrais deste estudo. Mostra o fluxo real de spec → implementação com o agente.

---

## 3. Engenharia de Prompts e "Cicatrizes"

### 3.1 Perguntas Estratégicas Elaboradas

---

#### Pergunta 1 — O que é Spec-Driven Development e como ele funciona?

**Prompt testado (v1 — genérico):**
```
O que é Spec-Driven Development e como ele funciona?
```
**Resultado:** Resposta estruturada com conceito central, fluxo em 5 etapas (`/specify → /plan → /tasks → /implement`) e 3 níveis de maturidade (spec-first, spec-anchored, spec-as-source). Boa base teórica, porém focada no GitHub Spec Kit — sem aplicação prática no Claude Code.

**Prompt refinado (v2 — com contexto, ainda amplo):**
```
Explique Spec-Driven Development no contexto de agentes de IA como Claude Code,
Cursor e Copilot. Foque em: (1) como a spec substitui o código como artefato
principal, (2) qual é o fluxo ideal spec → plan → implement, e (3) como isso
difere do desenvolvimento tradicional.
```
**Resultado:** Resposta bem estruturada nos 3 pontos pedidos — cobriu a spec como artefato principal (incluindo o conceito de *spec-as-source*), o fluxo completo com os comandos do GitHub Spec Kit (`/specify → /plan → /tasks → /implement`) e as diferenças do desenvolvimento tradicional (vibe coding, documentação viva, IA como executora de contratos). Profunda em teoria, mas ainda ancorada no GitHub Spec Kit — sem nenhum exemplo prático do Claude Code.

**Prompt refinado (v3 — foco no Claude Code):**
```
Explique Spec-Driven Development no contexto do Claude Code. Foque em:
(1) como a spec substitui o código como artefato principal no fluxo do Claude Code,
(2) qual é o fluxo ideal spec → plan → implement usando os recursos nativos do
Claude Code (CLAUDE.md, plan mode, hooks), e (3) como isso difere do
desenvolvimento tradicional sem agente.
```
**Resultado:** Resposta mais completa e aplicável das três — detalhou a spec como artefato executável (conceito de *spec-as-source*), o fluxo nativo do Claude Code com CLAUDE.md como memória persistente, os comandos do Spec Kit (`/speckit.specify → /speckit.plan → /speckit.tasks → /speckit.implement`) e o uso de hooks para automação. Trouxe também o conceito de "auto-memória" do agente entre sessões — algo ausente nas respostas anteriores.

**Cicatriz:** O v2 ainda mencionava Cursor e Copilot, o que fez a IA dispersar a resposta numa comparação de ferramentas. Restringir ao Claude Code no v3 forçou profundidade em vez de amplitude. **Lição: quanto mais restrito o escopo do prompt, mais útil a resposta para o seu contexto real.**

---

#### Pergunta 2 — Escrevendo uma Spec de Qualidade

**Prompt testado (v1):**
```
Como escrever uma boa spec?
```
**Resultado:** Resposta organizada em 5 blocos (foco no "o quê/porquê", elementos essenciais, fluxo iterativo com Spec Kit, spec viva e dicas de ouro) com referências ao `constitution.md` e ao comando `/speckit.clarify`. Boa estrutura, mas genérica — sem exemplos concretos de spec ruim vs. spec boa e sem critérios objetivos de "implementabilidade" por um agente.

**Prompt refinado (v2 — com restrição de papel):**
```
Você é um senior software engineer especialista em trabalhar com agentes de IA.
Quais são os critérios objetivos que tornam uma spec técnica "implementável" por
um agente de IA sem necessidade de perguntas de esclarecimento? Liste cada
critério com um exemplo de spec ruim vs. spec boa para o mesmo requisito.
```
**Resultado:** 5 critérios objetivos com exemplos spec ruim vs. spec boa para cada um: (1) foco no "o quê/porquê" sem solução técnica, (2) critérios de aceite mensuráveis, (3) mapeamento de erros e casos de borda, (4) contratos de interface com estrutura de dados explícita e (5) alinhamento com o `CLAUDE.md`/`constitution.md`. Finalizou com dica prática de usar `/speckit.clarify` antes do plano para fechar lacunas — diretamente aplicável.

**Cicatriz:** Atribuir um papel ("você é um senior...") antes da pergunta aumentou significativamente a profundidade da resposta.

---

#### Pergunta 3 — Refinamento Técnico Iterativo

**Prompt testado (v1):**
```
Como usar IA para refinamento técnico de uma feature?
```
**Resultado:** Resposta em 5 passos estruturados (`/specify → /clarify → validação → /plan → ciclo contínuo`) com comandos do Spec Kit para cada etapa. Cobriu `/speckit.checklist`, `/speckit.analyze` e o conceito de *spec-anchored*. Bem organizada, mas genérica demais — listou comandos sem mostrar como aplicar num refinamento técnico real de ponta a ponta.

**Prompt refinado (v3 — com estrutura de entrega esperada):**
```
Descreva um protocolo passo a passo de refinamento técnico de uma feature
usando IA. O protocolo deve cobrir: (1) como transformar um requisito de
negócio em spec técnica, (2) como revisar a spec com a IA identificando
ambiguidades, (3) como validar o plano de implementação antes de executar,
e (4) como documentar as decisões técnicas no repositório. Formato: etapas
numeradas com perguntas-exemplo para cada etapa.
```
**Resultado:** Protocolo em 4 etapas numeradas com perguntas-exemplo prontas para cada fase: (1) `/speckit.specify` para transformar requisito em spec funcional, (2) `/speckit.clarify` + `/speckit.checklist` para eliminar ambiguidades, (3) `/speckit.analyze` para validar o plano contra o `constitution.md` e detectar over-engineering, (4) atualização do `CLAUDE.md` e criação de PR detalhado. Diretamente aplicável sem adaptação.

**Cicatriz:** Especificar o *formato de saída* desejado ("etapas numeradas") foi tão importante quanto o conteúdo pedido.

---


### 3.2 Padrões Descobertos (Meta-aprendizados)

| Padrão | Descrição | Impacto |
|--------|-----------|---------|
| **Role Injection** | Definir o papel da IA antes da pergunta | Alto — muda o nível de profundidade |
| **Output Format** | Especificar o formato de saída esperado | Alto — elimina respostas vagas |
| **Delimiter Wrapping** | Usar `[TAG]...[/TAG]` para isolar artefatos | Médio — reduz alucinações |
| **Constraint Driven** | Adicionar restrições explícitas ("sem usar X") | Médio — direciona para solução desejada |
| **Example Anchoring** | Pedir "exemplo ruim vs. bom" | Alto — torna abstrato em concreto |

---

## 4. Miniguia de Estudo — Entrega Final

### 4.1 Resumos Estruturados

---

#### O que é Spec-Driven Development?

SDD é uma metodologia de engenharia de software onde a **especificação técnica é o artefato central** do processo de desenvolvimento. Em vez de escrever código diretamente ou documentar depois, você:

1. **Escreve a spec** — descreve comportamento esperado, contratos de interface, casos de uso e restrições
2. **Valida a spec** — revisa com a IA, time ou stakeholders antes de qualquer linha de código
3. **Implementa a partir da spec** — o código é consequência da spec, não o contrário
4. **Mantém a spec sincronizada** — spec e código evoluem juntos

**Por que isso importa na era dos agentes?**

Agentes de IA são extremamente capazes de *executar* tarefas bem definidas. Seu gargalo não é a capacidade técnica — é a qualidade da instrução que recebem. Uma spec ruim produz código ruim, mesmo com o melhor agente. Uma spec excelente produz código excelente.

---

#### O Fluxo Ideal: Spec → Plan → Implement

```
REQUISITO
    │
    ▼
[SPEC TÉCNICA]
 - Comportamento esperado
 - Contratos de API/interface
 - Casos de borda
 - Restrições e dependências
    │
    ▼ (revisão com IA)
[PLANO DE IMPLEMENTAÇÃO]
 - Arquivos a criar/modificar
 - Ordem de execução
 - Decisões técnicas documentadas
    │
    ▼ (aprovação humana)
[EXECUÇÃO]
 - Agente implementa o plano
 - Testes validam contra a spec
    │
    ▼
[DOCUMENTAÇÃO VIVA]
 - Spec atualizada com decisões tomadas
 - CHANGELOG ou ADRs registrados
```

---

#### Anatomia de uma Spec de Qualidade

Uma spec implementável por agentes de IA deve ter:

**1. Contexto claro**
> "Esta função faz parte do módulo de autenticação e é chamada após validação de JWT."

**2. Comportamento esperado (inputs → outputs)**
> "Dado um `userId` válido, retorna o perfil completo. Dado um `userId` inválido, lança `UserNotFoundError`."

**3. Casos de borda explícitos**
> "Se o banco estiver indisponível, propaga o erro sem swallow. Não usar cache neste endpoint."

**4. Restrições técnicas**
> "Deve ser compatível com Node 18+. Não introduzir novas dependências externas."

**5. Critério de aceite**
> "Os testes existentes em `auth.test.ts` devem continuar passando. Adicionar testes para os novos casos de borda."

---

#### SDD vs. Outras Metodologias

| Aspecto | TDD | BDD | SDD |
|---------|-----|-----|-----|
| Artefato central | Teste | Cenário (Gherkin) | Especificação técnica |
| Foco principal | Código correto | Comportamento de negócio | Contrato e intenção |
| Ideal para | Lógica de negócio | Comunicação com stakeholders | Trabalho com agentes de IA |
| Quando usar | Antes de codificar | Antes de testar | Antes de prompts para IA |

> SDD não substitui TDD ou BDD — complementa. A spec alimenta os testes (TDD) e os cenários (BDD).

---

### 4.2 Glossário

> Conceitos aprendidos ao longo do estudo, organizados do mais fundamental ao mais avançado.

#### Fundamentos do SDD

| Termo | O que aprendi |
|-------|---------------|
| **Spec-Driven Development (SDD)** | Metodologia onde a *especificação técnica* é o artefato central — você escreve a spec antes do código, e o agente implementa a partir dela. O código é consequência da spec, não o contrário. |
| **Spec (Especificação Técnica)** | Documento que descreve *o que* o sistema deve fazer, *como* deve se comportar e *quais* são suas restrições. Uma boa spec tem: contexto, comportamento esperado (input/output), casos de borda, restrições técnicas e critérios de aceite. |
| **Contract-First Design** | Prática de definir interfaces, APIs e contratos de dados *antes* de implementar. É a base conceitual do SDD — você fecha o contrato do comportamento antes de escrever qualquer linha de código. |
| **Acceptance Criteria** | Condições objetivas e mensuráveis que determinam se uma implementação satisfaz a spec. Sem isso, qualquer implementação pode ser considerada "correta". |
| **Spec Drift** | Quando o código evolui mas a spec não é atualizada, criando divergência entre documentação e realidade. É o maior inimigo da documentação viva e ocorre quando o ciclo spec → implement → atualizar-spec é quebrado. |

#### Claude Code e o Fluxo SDD

| Termo | O que aprendi |
|-------|---------------|
| **CLAUDE.md** | Arquivo lido pelo Claude Code antes de qualquer tarefa no projeto. É onde fica a "spec do projeto" — stack, padrões, restrições e convenções. Sem ele, o agente trabalha sem contexto e comete erros evitáveis. |
| **Plan Mode** | Modo do Claude Code onde o agente elabora um plano detalhado (arquivos a modificar, ordem de execução, decisões técnicas) *antes* de executar qualquer mudança. É o ponto de controle humano no fluxo SDD. |
| **Hooks** | Comandos configurados no Claude Code que executam automaticamente em resposta a eventos (ex: ao parar, ao iniciar uma tarefa). Permitem automatizar partes do fluxo SDD como validação e atualização de docs. |
| **Agente de IA** | Sistema capaz de executar sequências de ações autônomas para atingir um objetivo. No contexto do SDD com Claude Code, o agente é o executor da spec — sua qualidade de output depende diretamente da qualidade da spec que recebe. |

#### Engenharia de Prompts

| Termo | O que aprendi |
|-------|---------------|
| **Role Injection** | Técnica de definir o papel da IA no início do prompt ("Você é um senior engineer..."). Muda o nível de profundidade e especialização da resposta. Foi uma das primeiras cicatrizes deste estudo. |
| **Delimiter Wrapping** | Uso de marcadores como `[SPEC]...[/SPEC]` para isolar artefatos no prompt. Evita que a IA misture o conteúdo do artefato com as instruções e reduz alucinações. |
| **Output Format Constraint** | Especificar o formato de saída esperado no próprio prompt ("responda em etapas numeradas", "formato tabela"). Elimina respostas vagas e torna o output diretamente utilizável. |
| **Scope Restriction** | Restringir o escopo do prompt a uma ferramenta ou contexto específico em vez de pedir comparações amplas. Aprendido na evolução v2 → v3: focar só no Claude Code produziu respostas muito mais profundas e práticas. |
| **Iterative Refinement** | Processo de melhorar progressivamente um prompt por ciclos de feedback — testar, identificar o que ficou raso ou genérico, reformular com mais contexto ou restrição. É o coração da seção de cicatrizes. |

#### Documentação e Arquitetura

| Termo | O que aprendi |
|-------|---------------|
| **ADR (Architecture Decision Record)** | Documento que registra uma decisão técnica: contexto, o que foi decidido, alternativas descartadas e consequências. Parte essencial da documentação viva — sem ADRs, as decisões ficam na cabeça das pessoas. |
| **Living Documentation** | Documentação que é atualizada junto com o código, sempre refletindo o estado atual do sistema. No SDD, a spec *é* a documentação viva — ela deve ser atualizada após cada ciclo de implementação. |
| **Hallucination (Alucinação)** | Quando a IA gera informações incorretas com aparente confiança. Specs precisas e delimitadores no prompt reduzem significativamente alucinações, pois deixam menos espaço para a IA "inventar" comportamentos. |

---

### 4.3 Prompts Reutilizáveis

#### Bloco 1 — Refinamento de Requisito em Spec

```
Você é um senior software engineer especialista em escrever especificações
técnicas para agentes de IA. Transforme o requisito abaixo em uma spec técnica
completa e implementável. A spec deve incluir: (1) contexto do módulo/sistema,
(2) comportamento esperado com inputs e outputs, (3) casos de borda, (4)
restrições técnicas e (5) critérios de aceite mensuráveis.

[REQUISITO]
{descrever o requisito aqui}
[/REQUISITO]
```

---

#### Bloco 2 — Revisão e Diagnóstico de Spec

```
Analise a spec técnica abaixo e identifique:
1. Ambiguidades que podem levar a implementações divergentes do esperado
2. Requisitos implícitos não declarados explicitamente
3. Casos de borda não cobertos
4. Dependências técnicas não mencionadas
5. Conflitos com boas práticas de engenharia

Para cada problema encontrado, sugira a reformulação correta.

[SPEC]
{colar spec aqui}
[/SPEC]
```

---

#### Bloco 3 — Geração de Plano de Implementação

```
Com base na spec abaixo, gere um plano de implementação detalhado antes de
escrever qualquer código. O plano deve conter: (1) lista de arquivos a criar
ou modificar com justificativa, (2) ordem de execução das mudanças, (3)
decisões técnicas e alternativas consideradas, (4) riscos identificados e
como mitigá-los. Aguarde minha aprovação antes de implementar.

[SPEC]
{colar spec aqui}
[/SPEC]

Contexto do projeto: {descrever stack, padrões, restrições}
```

---

#### Bloco 4 — Documentação de Decisão Técnica (ADR)

```
Documente a decisão técnica abaixo no formato ADR (Architecture Decision Record):
- Título: decisão em uma linha
- Contexto: qual problema ou situação gerou essa decisão
- Decisão: o que foi decidido
- Alternativas consideradas: o que mais foi avaliado e por que foi descartado
- Consequências: impactos positivos e negativos da decisão

[DECISÃO]
{descrever a decisão técnica aqui}
[/DECISÃO]
```

---

#### Bloco 5 — Revisão de Código Contra a Spec

```
Compare a implementação abaixo com a spec original e verifique:
1. Todos os comportamentos especificados foram implementados?
2. Algum caso de borda da spec não foi tratado?
3. A implementação respeita todas as restrições técnicas declaradas?
4. Os critérios de aceite são atendidos?

Responda com: ✅ Conforme / ❌ Divergente para cada item, com explicação.

[SPEC]
{spec original}
[/SPEC]

[IMPLEMENTAÇÃO]
{código implementado}
[/IMPLEMENTAÇÃO]
```

---

#### Bloco 6 — Atualização de Documentação Viva

```
O código do módulo {nome do módulo} foi atualizado. Com base no diff abaixo,
atualize a documentação existente para refletir o estado atual. Mantenha o
estilo e estrutura da documentação existente. Destaque apenas o que mudou.

[DIFF]
{colar git diff aqui}
[/DIFF]

[DOCUMENTAÇÃO ATUAL]
{colar documentação existente}
[/DOCUMENTAÇÃO ATUAL]
```

---

#### Bloco 7 — Geração de CLAUDE.md / Contexto de Projeto

```
Com base nas informações abaixo sobre o projeto, gere um arquivo CLAUDE.md
completo que será lido por agentes de IA antes de qualquer tarefa. O arquivo
deve conter: visão geral do projeto, stack técnico, padrões de código adotados,
estrutura de diretórios relevante, comandos importantes e restrições que o
agente deve sempre respeitar.

[INFORMAÇÕES DO PROJETO]
{descrever o projeto, stack, padrões, etc.}
[/INFORMAÇÕES DO PROJETO]
```

---
