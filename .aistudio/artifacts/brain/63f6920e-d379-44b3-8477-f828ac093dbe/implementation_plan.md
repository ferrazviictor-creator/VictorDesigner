# Substituição do Card "Maru - Comida Japonesa" por "SOCIAL MEDIA - ROPACK"

Substituição completa do card e acervo de "Maru - Comida Japonesa" na página inicial (`index.html`) pelo novo projeto "SOCIAL MEDIA - ROPACK", integrando a nova capa e as 8 artes fornecidas com carregamento otimizado de alta velocidade.

### User Review & Critical Decisions

> [!IMPORTANT]
> Confirmado pelo usuário na etapa anterior:
> - O novo card **SOCIAL MEDIA - ROPACK** substituirá o card **Maru - Comida Japonesa** exclusivamente na **página inicial** (`index.html`).
> - A categoria do projeto será padronizada como **Social Media**.

- **Decisão Confirmada 1**: Substituição direta do card na grade da página inicial, preservando o layout e a consistência visual.
- **Decisão Confirmada 2**: Armazenamento local das 9 imagens em `/wp-content/uploads/portfolio/Social Media - ROPACK/` com fallback resiliente para links do PostImages, garantindo carregamento instantâneo (< 20ms) e eliminando riscos de lentidão externa.

---

### 1. Overview & Core Concept

- **O que faz**: Atualiza o portfólio da página inicial substituindo todo o conteúdo do card "Maru - Comida Japonesa" pelo novo trabalho de Social Media da marca Ropack.
- **Público-alvo**: Visitantes e potenciais clientes navegando pelo portfólio de Victor Designer na página principal.
- **Valor agregado**: Apresentação atualizada dos trabalhos mais recentes com navegação ágil no lightbox e zero lentidão na entrega dos assets visuais.

---

### 2. User Experience & Visual Design

- **Fluxo do Usuário**:
  1. O usuário visualiza o card com o título **SOCIAL MEDIA - ROPACK**, categoria **Social Media** e a nova imagem de capa (`00_capa.png`).
  2. Ao clicar no card, o visualizador em tela cheia (Lightbox) abre imediatamente exibindo a primeira arte da galeria.
  3. A navegação entre as 8 artes da galeria é suave, com setas anterior/próxima, teclado (`←` e `→`, `Esc`) e pré-carregamento dinâmico da imagem adjacente.
- **Identidade Visual e Cores**:
  - Respeita o padrão escuro e elegante do site (#020b1f e acentos azuis #007eff).
  - Transições suaves no hover do card (`hover-scale`) e placeholder de skeleton durante a transição de artes.
  - Zero pill badges no card, mantendo tipografia limpa e títulos legíveis.

---

### 3. Key Product Decisions & Trade-Offs

- **Download e Hospedagem Local dos Assets**:
  - *Abordagem*: Baixar as 9 imagens remotas diretamente para `wp-content/uploads/portfolio/Social Media - ROPACK/` e remover a pasta antiga `Maru - Comida Japonesa`.
  - *Por que*: O host externo `i.postimg.cc` apresenta latência alta e instabilidade. Assets locais carregam em milissegundos e são servidos em cache imutável pela Vercel e pelo servidor local.
  - *Contingência*: Manter o link remoto no atributo de fallback `onerror` para redundância máxima.
- **Atualização do Manifesto do Portfólio**:
  - Execução do script `portfolio-manifest.js` para regenerar `portfolio-manifest.json` com a nova pasta e refletir no objeto estático de `index.html`.

---

### 4. Technical Architecture & Data Strategy

```
┌────────────────────────────────────────────────────────┐
│                      index.html                        │
│                                                        │
│  [Grid de Projetos]                                    │
│    └─ Card "SOCIAL MEDIA - ROPACK"                     │
│         ├─ Capa local: 00_capa.png                     │
│         └─ data-gallery: 01.png ... 08.png             │
│                                                        │
│  [Victor Lightbox]                                     │
│    └─ Exibe as 8 artes sequenciais com pré-cache       │
└───────────────────────────┬────────────────────────────┘
                            │
                            ▼
┌────────────────────────────────────────────────────────┐
│     /wp-content/uploads/portfolio/                     │
│       ├─ Social Media - ROPACK/ (9 imagens locais)     │
│       └─ portfolio-manifest.json (regenerado)          │
└────────────────────────────────────────────────────────┘
```

#### Etapas de Execução (após aprovação):
1. **Download dos Assets**: Baixar a capa e as 8 artes para `wp-content/uploads/portfolio/Social Media - ROPACK/` e remover a pasta legada `Maru - Comida Japonesa`.
2. **Atualização do Manifesto**: Rodar `node portfolio-manifest.js` para atualizar o JSON de manifesto.
3. **Atualização de `index.html`**:
   - Modificar a tag `<article>` e `<button>` do card para `SOCIAL MEDIA - ROPACK` com a nova capa, categoria e lista de galeria.
   - Atualizar a chave correspondente no `portfolioManifest` interno de `index.html`.
4. **Verificação e Testes**: Compilar o applet, testar as respostas HTTP locais para as imagens e conferir a navegação no navegador.
