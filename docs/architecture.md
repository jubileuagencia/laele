# La Ele - Architecture Document

## Overview

| Campo | Valor |
|-------|-------|
| **Projeto** | La Ele |
| **Tipo** | Micro-app web client-side |
| **Complexidade** | Minimal (single file) |
| **PRD Referencia** | `docs/prd.md` |
| **Autor** | Aria (Architect) |
| **Data** | 2026-03-11 |

---

## Architecture Decision Records (ADRs)

### ADR-01: Single File Architecture

**Decisao:** Todo o app em um unico arquivo `index.html` com CSS e JS inline.

**Justificativa:**
- Zero complexidade de build/deploy
- Pode ser aberto diretamente no navegador (file://)
- Compartilhavel como um unico arquivo
- Nenhum servidor necessario
- Atende todos os requisitos do PRD sem overhead

**Alternativas descartadas:**
- Multi-file (HTML + CSS + JS separados) — overhead desnecessario para 1 tela
- Framework (React/Vue) — over-engineering para 1 botao
- Build tools (Vite/Webpack) — complexidade injustificada

### ADR-02: Web Speech API (SpeechSynthesis)

**Decisao:** Usar `window.speechSynthesis` nativa do navegador.

**Justificativa:**
- API nativa, zero dependencias
- Suporte em todos os browsers alvo (Chrome 33+, Firefox 49+, Edge 14+, Safari 7+)
- Funciona offline (vozes do sistema operacional)
- Latencia minima (< 100ms tipicamente)

**Riscos:**
- Vozes disponiveis variam por SO e browser
- Qualidade da voz `pt-BR` depende das vozes instaladas no SO
- Safari iOS pode requerer interacao do usuario antes de permitir audio

**Mitigacao:**
- Fallback visual caso `speechSynthesis` nao exista
- Clique do usuario ja serve como interacao (resolve restricao iOS)

### ADR-03: CSS Moderno sem Framework

**Decisao:** CSS vanilla com flexbox, gradientes, transitions e keyframes.

**Justificativa:**
- Suporte universal nos browsers alvo
- Zero overhead de framework CSS
- Total controle sobre animacoes
- Performance maxima (sem CSS nao utilizado)

---

## System Architecture

```
┌─────────────────────────────────────────┐
│              index.html                  │
│                                          │
│  ┌─────────────────────────────────────┐│
│  │           <style>                    ││
│  │  - Layout (flexbox center)           ││
│  │  - Button (gradient, hover, active)  ││
│  │  - Animations (@keyframes pulse)     ││
│  │  - Responsive (media queries)        ││
│  │  - Fallback message                  ││
│  └─────────────────────────────────────┘│
│                                          │
│  ┌─────────────────────────────────────┐│
│  │           <body>                     ││
│  │  - <h1> Titulo "La Ele"             ││
│  │  - <button> Botao principal          ││
│  │  - <p> Fallback message (hidden)     ││
│  └─────────────────────────────────────┘│
│                                          │
│  ┌─────────────────────────────────────┐│
│  │          <script>                    ││
│  │  - Feature detection                 ││
│  │  - Speech synthesis function         ││
│  │  - Event listener (click)            ││
│  │  - Fallback handler                  ││
│  └─────────────────────────────────────┘│
│                                          │
└─────────────────────────────────────────┘
         │
         │ click event
         ▼
┌─────────────────────┐
│  Web Speech API      │
│  (Browser Native)    │
│                      │
│  speechSynthesis     │
│    .speak(           │
│      new Utterance(  │
│        "la ele",     │
│        lang: pt-BR   │
│      )               │
│    )                 │
└─────────────────────┘
```

---

## File Structure

```
leaele/
├── index.html          # App completo (HTML + CSS + JS)
├── docs/
│   ├── prd.md          # Product Requirements Document
│   └── architecture.md # Este documento
└── TAREFAS.md          # Plano de tarefas e agentes
```

---

## Technology Stack

| Camada | Tecnologia | Versao | Justificativa |
|--------|-----------|--------|---------------|
| **Markup** | HTML5 | - | Semantico, universal |
| **Styling** | CSS3 | - | Flexbox, gradients, keyframes |
| **Logic** | JavaScript ES6+ | - | Arrow functions, const/let, template literals |
| **Voice** | Web Speech API | - | SpeechSynthesis nativo |
| **Server** | Nenhum | - | 100% client-side |
| **Build** | Nenhum | - | Zero tooling |
| **Dependencies** | Nenhuma | - | Zero deps |

---

## Component Design

### HTML Structure

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>La Ele</title>
    <!-- CSS inline -->
</head>
<body>
    <main>
        <h1>La Ele</h1>
        <button id="btn-la-ele">La Ele</button>
        <p id="fallback" hidden>Seu navegador nao suporta sintese de voz</p>
    </main>
    <!-- JS inline -->
</body>
</html>
```

### CSS Architecture

| Componente | Tecnica | Detalhes |
|------------|---------|----------|
| **Layout** | Flexbox | `display:flex; justify-content:center; align-items:center; min-height:100vh` |
| **Botao** | Gradient | `background: linear-gradient(...)` com cores vibrantes |
| **Hover** | Transform + Shadow | `transform: scale(1.05); box-shadow: ...` |
| **Click** | Keyframe animation | `@keyframes pulse { 0%{scale(1)} 50%{scale(0.95)} 100%{scale(1)} }` |
| **Responsive** | Viewport units + clamp | `font-size: clamp(1rem, 4vw, 2rem)` |

### JavaScript Architecture

```
Event Flow:
  1. DOMContentLoaded
     ├── Feature detection: window.speechSynthesis exists?
     │   ├── YES → attach click listener
     │   └── NO  → show fallback message
     │
  2. Button Click
     ├── Cancel any pending speech (speechSynthesis.cancel())
     ├── Create new SpeechSynthesisUtterance("la ele")
     ├── Set lang = "pt-BR"
     ├── Set rate = 1.0, pitch = 1.0
     └── speechSynthesis.speak(utterance)
```

---

## Cross-Cutting Concerns

### Performance
- Single HTTP request (1 arquivo)
- Zero JavaScript externo
- CSS inline (no FOUC)
- Tamanho estimado: < 5KB

### Browser Compatibility

| Browser | Versao Min | Web Speech API | Status |
|---------|-----------|----------------|--------|
| Chrome | 33+ | Full | Suportado |
| Firefox | 49+ | Full | Suportado |
| Edge | 14+ | Full | Suportado |
| Safari | 7+ | Full | Suportado |
| Safari iOS | 7+ | Requires gesture | Suportado (click = gesture) |

### Security
- Nenhum input do usuario processado
- Nenhuma comunicacao de rede
- Nenhum dado armazenado
- Risco de seguranca: inexistente

### Accessibility
- Botao `<button>` semantico (focusable, keyboard accessible)
- Contraste de cores adequado no botao
- `lang="pt-BR"` no `<html>` para screen readers

---

## Constraints & Limitations

| Constraint | Descricao | Mitigacao |
|-----------|-----------|-----------|
| **CON-01** | Vozes pt-BR podem nao estar instaladas em todos os SOs | Fala com voz default do sistema |
| **CON-02** | iOS Safari pode bloquear audio sem interacao | Clique do usuario ja e interacao |
| **CON-03** | Qualidade da voz varia entre plataformas | Aceitar variacao como parte da experiencia |

---

## Implementation Notes for @dev

1. Usar `speechSynthesis.cancel()` antes de cada novo `speak()` para evitar acumulo
2. Usar `lang: "pt-BR"` no utterance, nao depender da voz default
3. Testar em Chrome (melhor suporte TTS) e Safari iOS (mais restritivo)
4. CSS: usar `* { margin: 0; padding: 0; box-sizing: border-box; }` como reset minimo
5. O `<button>` deve ter `type="button"` explicitamente (prevenir submit em forms futuros)

---

*Documento criado por Aria (Architect) | v1.0 | 2026-03-11*
