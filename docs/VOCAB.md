# Vocabulary: web app screens and the code behind them

What the Improve button swaps vague words for. Each entry: the term, what it makes the agent do, and the phrases it replaces.

## 1. Architecture and structural primitives

- **design tokens**: take every colour, spacing, radius and font size from the project's existing variables; add a variable before adding a literal. (replaces vague phrase: "consistent look", "visual padronizado")
- **existing component first**: search the project's component folder and extend what is there before creating a new file. (replaces vague phrase: "reuse things", "seguindo o padrão")
- **primary action**: one button per view carries the filled style; every other action is outlined or text. (replaces vague phrase: "intuitive", "intuitiva", "fácil de usar")
- **page grid**: align every block to one set of columns and one spacing scale (4 or 8 px steps). (replaces vague phrase: "well organised", "bem organizada")
- **working depth**: include the filters, comparisons, views and shortcuts that people who use this screen every day rely on, all working. (replaces vague phrase: "professional", "profissional", "top", "completa")
- **server state vs. UI state**: fetched data lives in the project's data layer (cache, refetch); open panels and drafts live in the component. (replaces vague phrase: "good architecture", "bem estruturado")
- **URL as state**: filters, page and selected tab are in the query string, so reload, back and a shared link restore the view. (replaces vague phrase: "professional filters", "filtros profissionais")
- **boundary validation**: parse input once where it enters (form, API route) with the project's schema library, and trust the type after that. (replaces vague phrase: "secure", "seguro", "best practices", "melhores práticas")
- **single source of truth**: each value is stored once and everything else is derived from it. (replaces vague phrase: "no duplicated code", "sem gambiarra")
- **end-to-end paths**: list every path a person takes through the system and build each one whole (screen, API, data, test), until none is left as a stub. (replaces vague phrase: "complete system", "sistema completo")

## 2. Failure modes and anti-patterns to ban

- **template look**: name the defaults to stay away from: violet gradient, three equal icon cards, cream background, italic accent words in titles, "01/02/03" labels, pill-shaped buttons. (replaces vague phrase: "not generic", "que não pareça feito por IA")
- **card soup**: every piece of content boxed in its own bordered card, so nothing ranks above anything else. (replaces vague phrase: "less cluttered", "menos poluída")
- **happy-path only**: the screen works with sample data and has no loading, empty or error view. (replaces vague phrase: "production ready", "pronto para produção")
- **layout shift**: content jumps when data, fonts or images arrive because no space was held for them. (replaces vague phrase: "stable", "sem bugs visuais")
- **swallowed error**: a catch that logs or ignores the failure while the person sees nothing. (replaces vague phrase: "handle errors", "tratar erros")
- **request waterfall**: calls that do not depend on each other run one after the other. (replaces vague phrase: "fast loading", "carregamento rápido")
- **N+1 query**: one query for the list plus one more per row. (replaces vague phrase: "performant", "performático")
- **symptom patch**: a guard added where the crash shows instead of a fix where the wrong value is made. (replaces vague phrase: "fix it properly", "corrigir de vez")
- **speculative abstraction**: a wrapper, option or generic type with one caller. (replaces vague phrase: "scalable", "escalável")
- **drive-by change**: edits to files the request does not need. (replaces vague phrase: "don't break anything", "sem quebrar nada")

## 3. Quality metrics and verification primitives

- **acceptance check**: a sentence naming an action and the result that must be seen, run before saying done. (replaces vague phrase: "make sure it works", "garanta que funcione")
- **failing test first**: a test that reproduces the bug and fails before the fix, then passes. (replaces vague phrase: "test it well", "teste bem")
- **viewport pass**: open the screen at 375, 768 and 1440 px and fix overflow, wrapping and touch sizes. (replaces vague phrase: "responsive", "responsiva")
- **four states**: loading, empty, error and filled each drawn and looked at. (replaces vague phrase: "complete screen", "tela completa")
- **contrast ratio**: 4.5:1 for body text, 3:1 for large text and control edges, in both themes. (replaces vague phrase: "readable", "legível", "accessible", "acessível")
- **keyboard path**: the main task can be finished with Tab, Enter and Escape, with a visible focus ring. (replaces vague phrase: "good UX", "boa experiência")
- **interaction latency**: a click shows a response within 100 ms, even when the result takes longer. (replaces vague phrase: "fluid", "fluida", "snappy")
- **worst-case data**: try a 60-character name, zero rows, 1,000 rows and a missing field. (replaces vague phrase: "handles everything", "à prova de falhas")
- **reference screen**: name the project's best existing screen and compare the new one with it side by side. (replaces vague phrase: "same quality", "no mesmo nível")
- **evidence report**: end by listing what was run or opened, what it showed and what was not checked. (replaces vague phrase: "double-check everything", "revise tudo")

## 4. Craft and polish

- **visual hierarchy**: three text levels set by size, weight and colour, so the key figure or title is read first. (replaces vague phrase: "impressive", "impressionante", "bonita")
- **type scale**: a fixed ratio between sizes, tighter line height on titles, 60 to 75 characters per line of prose. (replaces vague phrase: "elegant", "elegante")
- **tabular numerals**: digits of equal width, right-aligned, so columns of values can be compared. (replaces vague phrase: "professional tables", "tabelas profissionais")
- **semantic colour**: each colour has one job (action, selection, status, a data series) and keeps it on every screen. (replaces vague phrase: "modern", "moderna", "sleek")
- **signature detail**: one visual idea drawn from the product's subject, used once and executed fully. (replaces vague phrase: "wow effect", "efeito uau", "criativa")
- **purposeful motion**: 150 to 250 ms ease-out on opacity and transform, only where it shows cause or place, off under reduced motion. (replaces vague phrase: "nice animations", "animações legais")
- **skeleton screen**: grey blocks in the shape of the coming content, shown only when the wait passes about 300 ms. (replaces vague phrase: "nice loading", "loading bonito")
- **interactive states**: hover, focus, pressed, disabled and busy styled for each control. (replaces vague phrase: "polished", "caprichada", "bem acabada")
- **specific microcopy**: buttons name the result ("Save invoice") and errors say what happened and what to do. (replaces vague phrase: "friendly texts", "textos amigáveis")
- **optical alignment**: nudge icons and labels until they look centred, and keep inner radius equal to outer radius minus padding. (replaces vague phrase: "pixel perfect", "perfeita nos detalhes")
