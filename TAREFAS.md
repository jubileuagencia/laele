# App "La Ele" - Plano de Tarefas

## Objetivo
Criar um app web com um botao que, ao ser clicado, fala "la ele" usando sintese de voz.

## Stack
- **Frontend:** HTML + CSS + JavaScript vanilla
- **API de Voz:** Web Speech API (SpeechSynthesis)
- **Dependencias externas:** Nenhuma
- **Complexidade:** SIMPLE

---

## Tarefas e Agentes Responsaveis

### TASK-01: Definir Requisitos do Produto
| Campo | Valor |
|-------|-------|
| **Agente** | `@pm` (Morgan) |
| **Comando** | `*create-prd` |
| **Status** | [x] Concluido |
| **Entrada** | Descricao do usuario: "botao que fala la ele ao clicar" |
| **Saida** | `docs/prd.md` |
| **Descricao** | Documentar requisitos funcionais e nao-funcionais do app |

**Requisitos Funcionais:**
- FR-01: O app deve exibir um botao centralizado na tela
- FR-02: Ao clicar no botao, o app deve reproduzir a fala "la ele" via sintese de voz
- FR-03: O botao deve ter feedback visual ao ser clicado

**Requisitos Nao-Funcionais:**
- NFR-01: Funcionar em navegadores modernos (Chrome, Firefox, Edge, Safari)
- NFR-02: Tempo de resposta da voz < 500ms apos o clique
- NFR-03: Layout responsivo (mobile e desktop)

---

### TASK-02: Definir Arquitetura
| Campo | Valor |
|-------|-------|
| **Agente** | `@architect` (Aria) |
| **Comando** | `*design-architecture` |
| **Status** | [x] Concluido |
| **Entrada** | PRD (TASK-01) |
| **Saida** | `docs/architecture.md` |
| **Descricao** | Definir stack tecnica e estrutura de arquivos |

**Decisoes Arquiteturais:**
- Single-page app (1 arquivo HTML com CSS e JS inline)
- Web Speech API nativa do browser (zero dependencias)
- Sem build tools, sem bundler, sem framework
- Estrutura de arquivos:
  ```
  leaele/
  └── index.html    # App completo (HTML + CSS + JS)
  ```

---

### TASK-03: Design UI/UX
| Campo | Valor |
|-------|-------|
| **Agente** | `@ux-design-expert` (Uma) |
| **Comando** | `*create-spec` |
| **Status** | [x] Concluido |
| **Entrada** | PRD + Arquitetura (TASK-01, TASK-02) |
| **Saida** | `docs/ui-spec.md` |
| **Descricao** | Definir design visual e interacoes do botao |

**Especificacoes de Design:**
- Botao grande e centralizado (vertical + horizontal)
- Cores vibrantes com gradiente
- Efeito hover (escala + sombra)
- Efeito ao clicar (animacao de pulse)
- Tipografia clara e legivel
- Fundo com cor suave de contraste

---

### TASK-04: Criar Story de Desenvolvimento
| Campo | Valor |
|-------|-------|
| **Agente** | `@sm` (River) |
| **Comando** | `*create-story` |
| **Status** | [x] Concluido |
| **Entrada** | PRD + Arquitetura + UI Spec |
| **Saida** | `docs/stories/1.1.la-ele-app.md` |
| **Descricao** | Criar story com acceptance criteria e checklist |

**Acceptance Criteria:**
- [ ] Pagina HTML carrega sem erros
- [ ] Botao visivel e centralizado
- [ ] Clique no botao reproduz voz "la ele"
- [ ] Funciona em Chrome, Firefox e Edge
- [ ] Layout responsivo em mobile

---

### TASK-05: Validar Story
| Campo | Valor |
|-------|-------|
| **Agente** | `@po` (Pax) |
| **Comando** | `*validate-story` |
| **Status** | [x] Concluido |
| **Entrada** | Story (TASK-04) |
| **Saida** | Validacao GO (10/10) |
| **Descricao** | Validar story com checklist de 10 pontos |

---

### TASK-06: Implementar o App
| Campo | Valor |
|-------|-------|
| **Agente** | `@dev` (Dex) |
| **Comando** | `*develop-story` |
| **Status** | [x] Concluido |
| **Entrada** | Story validada (TASK-05) |
| **Saida** | `index.html` |
| **Descricao** | Codificar o app com HTML, CSS e JavaScript |

**Implementacao:**
1. Criar estrutura HTML semantica
2. Estilizar botao com CSS (centralizado, responsivo, animado)
3. Implementar logica JavaScript:
   - Event listener no botao (click)
   - Criar `SpeechSynthesisUtterance("la ele")`
   - Configurar voz em portugues (`lang: "pt-BR"`)
   - Executar `speechSynthesis.speak(utterance)`
4. Adicionar fallback caso Web Speech API nao seja suportada

---

### TASK-07: QA Gate
| Campo | Valor |
|-------|-------|
| **Agente** | `@qa` (Quinn) |
| **Comando** | `*qa-gate` |
| **Status** | [ ] Pendente |
| **Entrada** | App implementado (TASK-06) |
| **Saida** | Veredicto PASS/FAIL |
| **Descricao** | Testar todos os acceptance criteria |

**Checklist de QA:**
- [ ] Botao renderiza corretamente
- [ ] Clique dispara sintese de voz
- [ ] Voz diz "la ele" em portugues
- [ ] Sem erros no console do browser
- [ ] Layout responsivo funciona
- [ ] Feedback visual no hover e click
- [ ] Funciona sem internet (Web Speech API local)

---

### TASK-08: Push e Deploy
| Campo | Valor |
|-------|-------|
| **Agente** | `@devops` (Gage) |
| **Comando** | `*push` |
| **Status** | [ ] Pendente |
| **Entrada** | App validado pelo QA (TASK-07) |
| **Saida** | Codigo no repositorio remoto |
| **Descricao** | Fazer push do codigo e deploy |

---

## Fluxo de Execucao

```
TASK-01 (@pm)
    |
    v
TASK-02 (@architect)
    |
    v
TASK-03 (@ux)
    |
    v
TASK-04 (@sm)
    |
    v
TASK-05 (@po)
    |
    v
TASK-06 (@dev)  <-- Implementacao principal
    |
    v
TASK-07 (@qa)
    |
    v
TASK-08 (@devops)
```

---

## Resumo dos Agentes

| Agente | Persona | Responsabilidade |
|--------|---------|------------------|
| `@pm` (Morgan) | Product Manager | Requisitos e PRD |
| `@architect` (Aria) | Arquiteta | Stack e estrutura |
| `@ux-design-expert` (Uma) | UX Designer | Design visual e interacao |
| `@sm` (River) | Scrum Master | Criacao da story |
| `@po` (Pax) | Product Owner | Validacao da story |
| `@dev` (Dex) | Desenvolvedor | Implementacao do codigo |
| `@qa` (Quinn) | QA Engineer | Testes e qualidade |
| `@devops` (Gage) | DevOps Engineer | Push e deploy |

---

*Documento gerado por @aiox-master*
*Projeto: La Ele | Complexidade: SIMPLE | Stack: HTML+CSS+JS*
