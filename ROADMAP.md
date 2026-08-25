# Roadmap Tailwind CSS — Do Zero ao Domínio Técnico

> Marque `[x]` conforme for aprendendo e testando na prática. Não risque só por ter lido — risque quando conseguir usar sem consultar a documentação.
>
> Cada nível tem uma pasta correspondente (`nivel-1/`, `nivel-2/`, ...) com um `index.html` já ligado ao `dist/output.css`. Pratique lá, use este arquivo como referência/checklist.

---

## NÍVEL 0 — Fundação (setup e mentalidade)

- [ OK ] Entender a diferença entre CSS tradicional e utility-first
- [ OK ] Instalar Tailwind via Vite (`npm create vite` + `@tailwindcss/vite`)
- [ OK ] Entender o que é o JIT engine (Just-In-Time) e por que classes só existem se usadas no código
- [ ] Configurar a extensão Tailwind CSS IntelliSense no VS Code/Cursor
- [ ] Entender a estrutura do `tailwind.config.js` (ou `@theme` no v4)
- [ ] Saber a diferença entre Tailwind v3 e v4 (config em JS vs. CSS-first com `@theme`)

---

## NÍVEL 1 — Layout Básico

### Box Model
- [ OK ] `p-*`, `px-*`, `py-*`, `pt/pr/pb/pl-*` (padding)
- [ OK ] `m-*`, `mx-*`, `my-*`, `-m-*` (margin negativa)
- [ ] `w-*`, `h-*`, `min-w-*`, `max-w-*`, `min-h-*`, `max-h-*`
- [ ] `size-*` (atalho pra w+h iguais, v4)
- [ ] `border`, `border-*` (largura), `border-{color}`
- [ ] `rounded-*` (todos os cantos e individuais: `rounded-t-*`, `rounded-tl-*`)
- [ ] Diferença entre `box-border` e `box-content`

### Display e Posicionamento
- [ ] `block`, `inline-block`, `inline`, `hidden`
- [ ] `relative`, `absolute`, `fixed`, `sticky`
- [ ] `top/right/bottom/left-*`, `inset-*`
- [ ] `z-*` (z-index)
- [ ] `overflow-*` (hidden, scroll, auto, visible)

---

## NÍVEL 2 — Flexbox (domínio completo)

- [ ] `flex`, `inline-flex`
- [ ] `flex-row`, `flex-col`, `flex-row-reverse`, `flex-col-reverse`
- [ ] `justify-start/center/end/between/around/evenly`
- [ ] `items-start/center/end/baseline/stretch`
- [ ] `self-*` (sobrescrever align-items de um item filho)
- [ ] `flex-wrap`, `flex-nowrap`, `flex-wrap-reverse`
- [ ] `flex-1`, `flex-auto`, `flex-initial`, `flex-none`
- [ ] `grow`, `grow-0`, `shrink`, `shrink-0`
- [ ] `gap-*`, `gap-x-*`, `gap-y-*`
- [ ] `order-*` (reordenar visualmente sem mudar o HTML)
- [ ] **Exercício prático:** criar um navbar responsivo só com flex
- [ ] **Exercício prático:** criar um footer com colunas usando flex-wrap

---

## NÍVEL 3 — Grid (domínio completo)

- [ ] `grid`, `inline-grid`
- [ ] `grid-cols-*` (1 a 12 + arbitrário)
- [ ] `grid-rows-*`
- [ ] `col-span-*`, `row-span-*`
- [ ] `col-start-*`, `col-end-*`, `row-start-*`, `row-end-*`
- [ ] `grid-flow-row`, `grid-flow-col`, `grid-flow-dense`
- [ ] `auto-cols-*`, `auto-rows-*`
- [ ] `place-items-*`, `place-content-*`, `place-self-*`
- [ ] Grid com `repeat()` e `minmax()` via arbitrary values: `grid-cols-[repeat(auto-fill,minmax(200px,1fr))]`
- [ ] **Exercício prático:** criar um dashboard com grid areas nomeadas
- [ ] **Exercício prático:** galeria de imagens tipo masonry usando grid

---

## NÍVEL 4 — Tipografia

- [ ] `font-sans`, `font-serif`, `font-mono` (e customizar no config)
- [ ] `text-xs` até `text-9xl` (escala completa)
- [ ] `font-thin` até `font-black` (pesos)
- [ ] `italic`, `not-italic`
- [ ] `leading-*` (line-height)
- [ ] `tracking-*` (letter-spacing)
- [ ] `text-left/center/right/justify`
- [ ] `underline`, `line-through`, `no-underline`
- [ ] `decoration-*` (cor, espessura e estilo do underline)
- [ ] `uppercase`, `lowercase`, `capitalize`, `normal-case`
- [ ] `truncate`, `line-clamp-*` (cortar texto com "...")
- [ ] `whitespace-*` (nowrap, pre, pre-wrap)
- [ ] `break-words`, `break-all`, `text-wrap`, `text-balance` (v4 — importante pra headlines)
- [ ] Entender por que `items-baseline` alinha texto de tamanhos diferentes melhor que `items-center`

---

## NÍVEL 5 — Cores e Fundo

- [ ] Escala completa de uma cor (50 a 950) e quando usar cada tom
- [ ] `bg-*`, `text-*`, `border-*` com cores
- [ ] Opacidade: `bg-black/50`, `text-white/80` (slash notation)
- [ ] `bg-gradient-to-*` + `from-*`, `via-*`, `to-*`
- [ ] `bg-[url('...')]`, `bg-cover`, `bg-center`, `bg-no-repeat`
- [ ] Entender contraste e acessibilidade de cor (WCAG AA mínimo)
- [ ] **Conceito de design:** cor semântica (success, warning, error) vs. cor decorativa

---

## NÍVEL 6 — Sombras, Efeitos e Filtros

- [ ] `shadow-sm` até `shadow-2xl`
- [ ] Sombra customizada via arbitrary value: `shadow-[0_8px_30px_rgb(0,0,0,0.08)]`
- [ ] `ring-*` (outline sem ocupar espaço no layout)
- [ ] `opacity-*`
- [ ] `blur-*`, `backdrop-blur-*` (efeito glassmorphism)
- [ ] `brightness-*`, `contrast-*`, `saturate-*`, `grayscale`
- [ ] `mix-blend-*`

---

## NÍVEL 7 — Responsividade (Mobile First de verdade)

- [ ] Entender que Tailwind é mobile-first (`md:flex` = "a partir de md, aplique flex")
- [ ] Breakpoints padrão: `sm` `md` `lg` `xl` `2xl` e seus valores em px
- [ ] Customizar breakpoints no config
- [ ] `max-md:*`, `max-lg:*` (aplicar só ABAIXO de um breakpoint)
- [ ] Combinar múltiplos breakpoints numa mesma propriedade
- [ ] **Exercício prático:** pegar um componente desktop-only e reconstruir mobile-first

---

## NÍVEL 8 — Estados e Interatividade

- [ ] `hover:`, `focus:`, `focus-visible:`, `active:`, `visited:`
- [ ] `disabled:`, `checked:`, `required:`, `invalid:`
- [ ] `first:`, `last:`, `odd:`, `even:`, `only:`
- [ ] `group` + `group-hover:` (hover no pai afeta filho)
- [ ] `peer` + `peer-checked:`, `peer-focus:` (ex: label reage a input)
- [ ] `has-*` (v4 — estilizar pai baseado em filho, sem JS)
- [ ] Combinação de múltiplos estados: `md:hover:bg-blue-600`

---

## NÍVEL 9 — Transições e Animações

- [ ] `transition`, `transition-all`, `transition-colors`, `transition-transform`
- [ ] `duration-*`, `ease-*` (linear, in, out, in-out)
- [ ] `delay-*`
- [ ] `scale-*`, `rotate-*`, `translate-x/y-*`, `skew-*`
- [ ] `animate-spin`, `animate-ping`, `animate-pulse`, `animate-bounce` (built-in)
- [ ] Criar `@keyframes` customizado no config e usar via `animate-[nome_duração]`
- [ ] Entender `transform-origin`
- [ ] Respeitar `prefers-reduced-motion` (acessibilidade — `motion-reduce:` / `motion-safe:`)

---

## NÍVEL 10 — Arbitrary Values e Customização Avançada

- [ ] Sintaxe de arbitrary values: `w-[327px]`, `top-[117px]`, `bg-[#1da1f2]`
- [ ] Arbitrary properties: `[mask-type:luminance]`
- [ ] Usar variáveis CSS dentro de arbitrary values: `bg-[var(--minha-cor)]`
- [ ] `!` importante: `!text-red-500` (força especificidade)
- [ ] Extender o `theme` no config (cores, fontes, espaçamentos próprios da marca)
- [ ] Diferença entre `extend` e sobrescrever o theme inteiro
- [ ] Criar plugins customizados (`plugin(function({ addUtilities }) {...})`)

---

## NÍVEL 11 — Arquitetura e Organização de Código

- [ ] Quando (e quando NÃO) usar `@apply`
- [ ] Extrair componentes React/Vue em vez de abusar de `@apply`
- [ ] Convenção de ordenação de classes (layout → box model → tipografia → cor → efeitos)
- [ ] Usar `clsx` ou `tailwind-merge` pra classes condicionais sem conflito
- [ ] Organizar design tokens (cores, spacing) de forma que decisão de design fique centralizada, não espalhada
- [ ] Entender como isso se aplica num Design System real (tokens compartilhados entre componentes)

---

## NÍVEL 12 — Tailwind v4 específico (o que mudou)

- [ ] `@theme` no CSS em vez de `tailwind.config.js`
- [ ] `@import "tailwindcss"` em vez de `@tailwind base/components/utilities`
- [ ] Container queries nativas: `@container`, `@sm:`, `@lg:` (componente reage ao PAI, não à tela)
- [ ] `text-shadow-*` (novo no v4)
- [ ] `mask-*` utilities nativas
- [ ] Cores em OKLCH em vez de HEX/RGB por padrão

---

## NÍVEL 13 — Ecossistema (o que profissionais combinam com Tailwind)

- [ ] shadcn/ui — componentes prontos que você copia e customiza (não é lib npm tradicional)
- [ ] Radix UI — primitivos acessíveis por baixo do shadcn
- [ ] Framer Motion — animações mais complexas que o Tailwind puro não cobre
- [ ] `tailwindcss-animate` plugin
- [ ] Headless UI

---

## NÍVEL 14 — Acessibilidade (frequentemente esquecido)

- [ ] `sr-only`, `not-sr-only` (conteúdo só pra leitor de tela)
- [ ] Garantir `focus-visible` visível em todo elemento interativo (nunca remover outline sem substituir)
- [ ] Contraste mínimo de cor (texto vs. fundo)
- [ ] Tamanho mínimo de área clicável em mobile (44x44px é referência comum)

---

## NÍVEL 15 — Projetos práticos (aplicar tudo)

- [ ] Landing page completa (hero, features, pricing, footer) — responsiva do zero
- [ ] Dashboard com sidebar + grid de cards + gráficos
- [ ] Sistema de design próprio (paleta, tipografia, componentes reutilizáveis documentados)
- [ ] Componente de formulário completo com estados de erro/sucesso/loading
- [ ] Replicar (sem copiar código-fonte) o layout de um site profissional que você admira, só olhando visualmente

---

## Como usar esse roadmap

1. Não pule níveis achando que "já sabe" — teste cada item construindo algo pequeno, não só lendo.
2. Quando um item te travar de verdade (não simples esquecimento de sintaxe), anota o que travou — isso vira material de estudo dirigido.
3. O nível 15 (projetos) deveria rodar **em paralelo** desde o nível 2, não só no final — é onde o conhecimento gruda.
4. Guarda esse arquivo e volta nele a cada poucas semanas pra ver seu progresso real.

## Como rodar o ambiente local

```bash
./tailwindcss -i ./src/input.css -o ./dist/output.css --watch
```

Deixa esse comando rodando num terminal e abre os arquivos `nivel-X/index.html` no navegador. Toda vez que você salvar um HTML usando uma classe nova, o `dist/output.css` recompila sozinho.
