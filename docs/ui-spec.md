# La Ele - UI/UX Specification

## Overview

| Campo | Valor |
|-------|-------|
| **Projeto** | La Ele |
| **Tipo** | Micro-app single-screen |
| **PRD** | `docs/prd.md` |
| **Arquitetura** | `docs/architecture.md` |
| **Autor** | Uma (UX/UI Designer) |
| **Data** | 2026-03-11 |

---

## User Journey

```
Usuario abre pagina
       |
       v
  Ve o botao "La Ele"
  (grande, colorido, centralizado)
       |
       v
  Passa o mouse por cima (hover)
  → botao cresce suavemente + sombra aumenta
       |
       v
  Clica no botao
  → animacao pulse + voz "la ele"
       |
       v
  Sorri. Clica de novo.
```

**Tempo total ate primeira interacao:** < 1 segundo (zero learning curve)

---

## Design Tokens

### Colors

| Token | Valor | Uso |
|-------|-------|-----|
| `--bg-primary` | `#1a1a2e` | Fundo da pagina (azul escuro profundo) |
| `--bg-secondary` | `#16213e` | Gradiente do fundo |
| `--btn-gradient-start` | `#e94560` | Botao - inicio do gradiente (vermelho vibrante) |
| `--btn-gradient-end` | `#0f3460` | Botao - fim do gradiente (azul profundo) |
| `--btn-text` | `#ffffff` | Texto do botao (branco) |
| `--title-text` | `#eee` | Texto do titulo |
| `--shadow-color` | `rgba(233, 69, 96, 0.4)` | Sombra do botao (rosa translucido) |
| `--shadow-hover` | `rgba(233, 69, 96, 0.6)` | Sombra hover (mais intensa) |

### Typography

| Token | Valor | Uso |
|-------|-------|-----|
| `--font-family` | `'Segoe UI', system-ui, -apple-system, sans-serif` | Tipografia principal |
| `--title-size` | `clamp(2rem, 6vw, 4rem)` | Titulo "La Ele" |
| `--btn-size` | `clamp(1.2rem, 4vw, 2rem)` | Texto do botao |
| `--title-weight` | `800` | Peso do titulo |
| `--btn-weight` | `700` | Peso do texto do botao |

### Spacing

| Token | Valor | Uso |
|-------|-------|-----|
| `--btn-padding-x` | `clamp(2rem, 8vw, 4rem)` | Padding horizontal do botao |
| `--btn-padding-y` | `clamp(1rem, 3vw, 1.5rem)` | Padding vertical do botao |
| `--btn-radius` | `50px` | Border radius (pill shape) |
| `--gap` | `2rem` | Espaco entre titulo e botao |

### Animation

| Token | Valor | Uso |
|-------|-------|-----|
| `--transition-speed` | `0.3s` | Transicoes hover/active |
| `--transition-easing` | `cubic-bezier(0.4, 0, 0.2, 1)` | Curva de easing |
| `--pulse-duration` | `0.4s` | Duracao da animacao pulse |

---

## Layout Specification

### Tela Unica

```
┌──────────────────────────────────────────┐
│                                          │
│           (fundo gradiente               │
│            #1a1a2e → #16213e)            │
│                                          │
│                                          │
│              LA ELE                      │
│           (titulo, #eee,                 │
│            clamp 2-4rem)                 │
│                                          │
│         ┌──────────────────┐             │
│         │                  │             │
│         │     LA ELE       │             │
│         │   (botao pill)   │             │
│         │                  │             │
│         └──────────────────┘             │
│          gradiente vermelho→azul         │
│          sombra rosa                     │
│                                          │
│                                          │
│                                          │
└──────────────────────────────────────────┘
```

**Centralizacao:** Flexbox com `justify-content: center` + `align-items: center` + `min-height: 100vh`

**Direcao:** `flex-direction: column` (titulo acima, botao abaixo)

---

## Component Specs

### Botao "La Ele" (Atom)

#### Estado Default

| Propriedade | Valor |
|------------|-------|
| **Background** | `linear-gradient(135deg, #e94560, #0f3460)` |
| **Color** | `#ffffff` |
| **Font-size** | `clamp(1.2rem, 4vw, 2rem)` |
| **Font-weight** | `700` |
| **Padding** | `clamp(1rem, 3vw, 1.5rem) clamp(2rem, 8vw, 4rem)` |
| **Border** | `none` |
| **Border-radius** | `50px` (pill) |
| **Box-shadow** | `0 8px 32px rgba(233, 69, 96, 0.4)` |
| **Cursor** | `pointer` |
| **Text-transform** | `uppercase` |
| **Letter-spacing** | `2px` |

#### Estado Hover

| Propriedade | Transicao |
|------------|-----------|
| **Transform** | `scale(1.05)` |
| **Box-shadow** | `0 12px 40px rgba(233, 69, 96, 0.6)` |
| **Transition** | `all 0.3s cubic-bezier(0.4, 0, 0.2, 1)` |

#### Estado Active (Click)

| Propriedade | Transicao |
|------------|-----------|
| **Transform** | `scale(0.98)` (press-in imediato) |
| **Animation** | `pulse 0.4s ease` (apos o press) |

#### Animacao Pulse (Keyframes)

```
@keyframes pulse {
  0%   { transform: scale(0.98); }
  50%  { transform: scale(1.08); }
  100% { transform: scale(1.00); }
}
```

**Timing:** Dispara no click, dura 0.4s, coincide com inicio da fala.

### Titulo "La Ele" (Atom)

| Propriedade | Valor |
|------------|-------|
| **Tag** | `<h1>` |
| **Color** | `#eeeeee` |
| **Font-size** | `clamp(2rem, 6vw, 4rem)` |
| **Font-weight** | `800` |
| **Text-transform** | `uppercase` |
| **Letter-spacing** | `4px` |
| **Margin-bottom** | `2rem` |

### Fallback Message (Atom)

| Propriedade | Valor |
|------------|-------|
| **Tag** | `<p>` |
| **Visibilidade** | `hidden` por default, visivel se Web Speech API ausente |
| **Color** | `rgba(255, 255, 255, 0.6)` |
| **Font-size** | `0.9rem` |
| **Posicao** | Abaixo do botao, margin-top 2rem |

---

## Responsive Breakpoints

| Viewport | Comportamento |
|----------|--------------|
| **< 360px** | Titulo: 2rem, Botao: padding reduzido, font 1.2rem |
| **360-768px** | Escala fluida via `clamp()` |
| **768-1200px** | Tamanhos intermediarios |
| **> 1200px** | Titulo: 4rem, Botao: padding maximo, font 2rem |

**Estrategia:** `clamp()` para escala fluida sem media queries. O layout e intrinsecamente responsivo por ser flexbox centralizado.

---

## Interaction Design

### Micro-interacoes

| Evento | Feedback Visual | Feedback Auditivo | Timing |
|--------|----------------|-------------------|--------|
| **Hover** | Scale 1.05x + sombra intensifica | Nenhum | 0.3s ease |
| **Mouse-down** | Scale 0.98x (press-in) | Nenhum | Imediato |
| **Click** | Animacao pulse (0.98 → 1.08 → 1.0) | Voz "la ele" (pt-BR) | 0.4s |
| **Focus** | Outline visivel (acessibilidade) | Nenhum | Imediato |

### Fluxo de Audio

```
Click → speechSynthesis.cancel() → new Utterance("la ele") → speak()
         (cancela anterior)         (lang: pt-BR)             (reproduz)
```

**Cliques rapidos:** Cada clique cancela a fala anterior e inicia uma nova. Sem acumulo.

---

## Visual Mood

**Vibe:** Dark, moderno, neon-inspired. O botao e o unico elemento vibrante na tela escura, criando foco visual natural.

**Inspiracao:**
- Gradiente dark (apps modernos, Spotify-like background)
- Botao neon/vibrante (call-to-action forte)
- Sombra colorida (glow effect sutil)
- Minimalismo extremo (1 elemento interativo)

---

## Checklist de Entrega para @dev

- [ ] Fundo gradiente dark (#1a1a2e → #16213e)
- [ ] Titulo "LA ELE" centralizado, branco, bold
- [ ] Botao pill com gradiente vermelho→azul
- [ ] Sombra rosa/glow no botao
- [ ] Hover: scale 1.05 + sombra mais forte
- [ ] Click: animacao pulse 0.4s
- [ ] Texto uppercase com letter-spacing
- [ ] Responsivo via clamp() (sem media queries)
- [ ] Fallback message oculto por default
- [ ] Font: system-ui stack

---

*Documento criado por Uma (UX/UI Designer) | v1.0 | 2026-03-11*
