# La Ele - Product Requirements Document (PRD)

## Goals and Background Context

### Goals

- Criar um app web simples e divertido que reproduz a fala "la ele" ao clicar em um botao
- Oferecer uma experiencia instantanea sem necessidade de instalacao ou cadastro
- Demonstrar uso da Web Speech API nativa do navegador
- Entregar um produto funcional com zero dependencias externas

### Background Context

O "La Ele" e um micro-app de entretenimento que utiliza a Web Speech API do navegador para sintetizar voz. A ideia e simples: o usuario clica em um botao e ouve "la ele" sendo falado pelo navegador. Este tipo de app viral e leve serve como ferramenta de humor e pode ser compartilhado facilmente. A simplicidade e a proposta: um clique, uma reacao.

### Change Log

| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2026-03-11 | 1.0 | Criacao inicial do PRD | Morgan (PM) |

---

## Requirements

### Functional

- **FR-01:** O app deve exibir uma pagina com um botao centralizado na tela com o texto "La Ele"
- **FR-02:** Ao clicar no botao, o app deve reproduzir a fala "la ele" usando a Web Speech API (SpeechSynthesis)
- **FR-03:** A voz sintetizada deve usar o idioma portugues brasileiro (`pt-BR`)
- **FR-04:** O botao deve exibir feedback visual ao ser clicado (animacao de pulse ou escala)
- **FR-05:** O botao deve ter efeito hover para indicar interatividade
- **FR-06:** O app deve exibir uma mensagem de fallback caso o navegador nao suporte Web Speech API

### Non Functional

- **NFR-01:** O app deve carregar em menos de 1 segundo (single file, zero dependencias)
- **NFR-02:** O tempo entre o clique e a reproducao da voz deve ser inferior a 500ms
- **NFR-03:** O layout deve ser responsivo, funcionando em telas de 320px ate 4K
- **NFR-04:** O app deve funcionar nos navegadores modernos: Chrome 90+, Firefox 90+, Edge 90+, Safari 15+
- **NFR-05:** O app deve funcionar offline apos o primeiro carregamento (Web Speech API local)
- **NFR-06:** Zero dependencias externas - todo o codigo em um unico arquivo HTML

---

## User Interface Design Goals

### Overall UX Vision

Experiencia minimalista e imediata. O usuario abre a pagina e ve apenas um botao grande e convidativo. Nao ha distracao, menu, ou navegacao. Um unico elemento de interacao com feedback claro.

### Key Interaction Paradigms

- **Single Action:** Uma unica acao possivel (clicar o botao)
- **Instant Feedback:** Feedback visual imediato (animacao) + feedback auditivo (voz)
- **Zero Learning Curve:** Nenhuma instrucao necessaria

### Core Screens and Views

- **Tela Unica:** Pagina com fundo colorido, botao centralizado, e titulo opcional
- **Estado Hover:** Botao com escala aumentada e sombra mais pronunciada
- **Estado Active/Click:** Animacao de pulse no botao durante a reproducao da voz
- **Estado Fallback:** Mensagem "Seu navegador nao suporta sintese de voz" caso Web Speech API nao esteja disponivel

### Accessibility: None

App de entretenimento simples, sem requisitos formais de acessibilidade. Porem, o botao deve ter contraste adequado para legibilidade basica.

### Branding

- Estilo divertido e moderno
- Cores vibrantes (gradiente no botao)
- Tipografia bold e grande
- Visual clean sem elementos desnecessarios

### Target Device and Platforms: Web Responsive

Todos os dispositivos com navegador moderno - desktop, tablet e mobile.

---

## Technical Assumptions

### Repository Structure: Single File

Projeto single-file. Um unico `index.html` contendo HTML, CSS e JavaScript inline.

### Service Architecture

Nenhuma. App 100% client-side sem backend, sem API externa, sem servidor.

### Testing Requirements

- Teste manual nos navegadores alvo (Chrome, Firefox, Edge, Safari)
- Verificacao de responsividade em diferentes viewports
- Verificacao de fallback quando Web Speech API nao disponivel

### Additional Technical Assumptions and Requests

- Web Speech API (`window.speechSynthesis`) e a unica API utilizada
- `SpeechSynthesisUtterance` com `lang: "pt-BR"` para voz em portugues
- CSS moderno: flexbox para centralizacao, gradientes, transitions, keyframes
- Sem JavaScript frameworks (React, Vue, etc.)
- Sem CSS frameworks (Tailwind, Bootstrap, etc.)
- Sem build tools (Webpack, Vite, etc.)
- O arquivo pode ser aberto diretamente no navegador (double-click no `index.html`)

---

## Epic List

### Epic 1: App "La Ele" Completo

Entregar o app funcional com botao, sintese de voz, design responsivo e fallback. Como o projeto e extremamente simples (1 arquivo, zero infra), um unico epic e suficiente para entregar todo o valor.

---

## Epic 1: App "La Ele" Completo

**Goal:** Criar e entregar um app web funcional que reproduz "la ele" por sintese de voz ao clicar em um botao, com design atraente e responsivo.

### Story 1.1: Estrutura HTML e Layout Base

**Como** usuario,
**Eu quero** ver uma pagina com um botao centralizado,
**Para que** eu saiba exatamente onde clicar.

**Acceptance Criteria:**

1. Pagina HTML5 valida com meta viewport para responsividade
2. Botao centralizado vertical e horizontalmente usando flexbox
3. Titulo "La Ele" visivel acima do botao
4. Fundo com cor suave (gradiente ou cor solida)
5. Tipografia legivel e moderna (system fonts)

### Story 1.2: Estilizacao e Feedback Visual

**Como** usuario,
**Eu quero** que o botao tenha visual atraente e feedback ao interagir,
**Para que** a experiencia seja divertida e responsiva.

**Acceptance Criteria:**

1. Botao com gradiente de cores vibrantes
2. Efeito hover: escala 1.05x + sombra aumentada
3. Efeito active/click: animacao pulse (CSS keyframes)
4. Transicoes suaves (300ms)
5. Layout responsivo: botao se adapta de 320px a 4K
6. Cursor pointer no hover

### Story 1.3: Sintese de Voz "La Ele"

**Como** usuario,
**Eu quero** ouvir "la ele" quando clico no botao,
**Para que** eu tenha a experiencia de humor pretendida.

**Acceptance Criteria:**

1. Ao clicar no botao, `SpeechSynthesisUtterance("la ele")` e executado
2. A voz usa `lang: "pt-BR"` para pronuncia correta em portugues
3. Tempo entre clique e inicio da fala < 500ms
4. Cliques multiplos rapidos nao acumulam falas (cancelar utterance anterior)
5. Mensagem de fallback exibida se `window.speechSynthesis` nao existir
6. Sem erros no console do navegador

---

## Checklist Results Report

Checklist sera executado apos validacao do PRD pelo usuario.

---

## Next Steps

### UX Expert Prompt

> @ux-design-expert: Crie a especificacao de UI para o app "La Ele" com base neste PRD. Foco no design do botao, animacoes e responsividade. Referencia: `docs/prd.md`

### Architect Prompt

> @architect: Defina a arquitetura tecnica para o app "La Ele" com base neste PRD. Stack: HTML+CSS+JS vanilla, single file, Web Speech API. Referencia: `docs/prd.md`

---

*Documento criado por Morgan (PM) | v1.0 | 2026-03-11*
