[Versão em Português](#portugues) | [English Version](#english)

---

<a id="portugues"></a>

### Versão em Português

# Barbearia Estilo Livre — Otimização de Performance
**Projeto desenvolvido por Chrys Penalber**

Otimização de performance de um projeto front-end existente, com medição antes e depois utilizando o **Lighthouse** (Chrome DevTools). Projeto desenvolvido para o curso de **Engenharia Front-end da EBAC**.

A nota de Performance subiu de **83 para 98** e o LCP caiu de **4,6 s para 2,0 s**.

---

## Objetivos

- Medir a performance inicial do projeto e identificar os gargalos.
- Converter e redimensionar as imagens para formatos modernos.
- Aplicar minificação nos arquivos HTML e CSS.
- Remover trechos de código não utilizados.
- Substituir bibliotecas por versões mais enxutas quando aplicável.
- Medir novamente e documentar o comparativo.

---

## Links

- **Repositório no GitHub:** *https://github.com/chryspenalber/tarefa-26-performance*
- **Live Site:** *https://chryspenalber.github.io/tarefa-26-performance/*
- **Projeto original:** *https://github.com/chryspenalber/tarefa-14-bootstrap*

---

## Descrição do Projeto

Site institucional de uma barbearia fictícia, a **Barbearia Estilo Livre**. É uma página única construída com **Bootstrap 5.3.3** carregado via CDN, composta por header com menu responsivo, banner de destaque, seção de serviços com três cards, carrossel de depoimentos e rodapé.

O projeto foi originalmente desenvolvido na tarefa 14 do curso. Para esta atividade, o código foi copiado para um novo repositório, mantendo o original intacto como referência.

---

## Estrutura do Projeto

```text
tarefa-26-performance/
│
├── css/
│   ├── style.css              original, editável
│   └── style.min.css          minificado (carregado pela página)
│
├── img/
│   ├── logo.webp
│   ├── banner.webp
│   ├── corte.webp
│   ├── barba.webp
│   └── hidratacao.webp
│
├── relatorios/
│   ├── lighthouse-antes.pdf
│   ├── lighthouse-antes.png
│   ├── lighthouse-depois.pdf
│   └── lighthouse-depois.png
│
├── index.html                 arquivo servido
├── index.min.html             minificado
└── README.md
```

---

## Tecnologias e Ferramentas

- HTML5
- CSS3
- Bootstrap 5.3.3
- Lighthouse 13.4.0
- Chrome DevTools
- Squoosh (conversão e redimensionamento de imagens)
- Minify, extensão do VS Code (minificação)
- GitHub Pages

---

## Gargalos Identificados

### Metodologia

Para que a comparação fosse justa, as medições de antes e depois seguiram exatamente as mesmas condições:

- Lighthouse 13.4.0, modo **Mobile** com Moto G Power emulado e throttling Slow 4G.
- Janela anônima, com o DevTools encaixado na mesma janela do site.
- Medições feitas no site publicado no GitHub Pages, nunca em `file://`.
- Três execuções de cada, utilizando a **mediana**, já que a nota do Lighthouse oscila entre execuções.

### Notas iniciais

| Categoria | Nota |
|---|---|
| Performance | 🟠 83 |
| Accessibility | 🟠 80 |
| Best Practices | 🟢 100 |
| SEO | 🟢 91 |

**Métricas:** FCP 1,7 s · **LCP 4,6 s** 🔴 · TBT 0 ms · CLS 0

O **LCP (Largest Contentful Paint)** era o maior problema. Ele mede quanto tempo leva até o maior elemento visível da tela terminar de carregar, que nesta página é o banner de fundo. Com 4,6 segundos, era a única métrica na faixa vermelha.

### Problemas apontados pelo relatório

| Gargalo | Economia estimada | Ação |
|---|---|---|
| Improve image delivery | 366 KiB | ✅ Atacado |
| Use efficient cache lifetimes | 533 KiB | ⚠️ Não atacado |
| Render-blocking requests | 800 ms | ✅ Atacado parcialmente |
| Reduce unused CSS | 30 KiB | ⚠️ Não atacado |
| Imagens sem `width` e `height` | | ✅ Atacado |
| Imagens sem `loading="lazy"` | | ✅ Atacado |
| Estilo declarado e não aplicado | | ✅ Atacado |
| Biblioteca com módulo não utilizado | | ✅ Atacado |

---

## Melhorias Aplicadas

### 1. Conversão das imagens para WebP

Todas as imagens foram convertidas para **WebP** com qualidade 75 (o banner em 65) e redimensionadas para o tamanho em que realmente aparecem na tela: logo para 100 px de largura, banner para 1200 px e corte para 700 px. As imagens de barba e hidratação já eram pequenas e mantiveram o tamanho original.

| Arquivo | Antes | Depois | Redução |
|---|---|---|---|
| `logo.png` → `logo.webp` | 320 KB | 2,43 KB | **99,2%** |
| `banner.jpg` → `banner.webp` | 181 KB | 94,7 KB | 48% |
| `corte.jpg` → `corte.webp` | 63 KB | 21 KB | 67% |
| `barba.jpg` → `barba.webp` | 6 KB | 5,21 KB | 13% |
| `hidratacao.jpg` → `hidratacao.webp` | 6 KB | 5,70 KB | 5% |
| **TOTAL** | **576 KB** | **129 KB** | **78%** |

**O caso da logo.** O arquivo `logo.png` tinha 1074×1076 pixels e era exibido com `width="50"`. Eram 320 KB baixados para desenhar um ícone de 50 pixels, já que o navegador precisava carregar a imagem inteira e só depois reduzi-la. Sozinha, a logo respondia por mais da metade de todo o peso de imagens do site.

### 2. Dimensões explícitas e carregamento sob demanda

```html
<img src="img/corte.webp" alt="Corte de Cabelo" width="700" height="467" loading="lazy">
```

Os atributos `width` e `height` permitem que o navegador reserve o espaço da imagem antes que ela carregue, evitando que o conteúdo se desloque na tela.

O `loading="lazy"` foi aplicado às três imagens dos cards de serviços, que ficam abaixo da dobra e só são baixadas quando o usuário rola até perto delas. A logo ficou deliberadamente sem `lazy`, por aparecer no topo: aplicar carregamento sob demanda a um elemento visível de imediato atrasaria a renderização e pioraria a nota.

### 3. Remoção de código não utilizado

A regra `.home__title` foi removida do `style.css`. Nenhum elemento do HTML usava essa classe, já que o `<h1>` do banner utiliza as classes `display-3 fw-bold` do próprio Bootstrap. Após a remoção o título continuou visualmente idêntico, o que confirma que se tratava de código morto.

### 4. Substituição por versão enxuta da biblioteca

```diff
- <script src=".../bootstrap.bundle.min.js"></script>
+ <script src=".../bootstrap.min.js"></script>
```

O sufixo `bundle` indica um pacote que junta o JavaScript do Bootstrap ao **Popper.js**, necessário apenas para tooltips, dropdowns e popovers. Nenhum desses componentes existe nesta página.

Após a troca, foram testados o menu hambúrguer em modo mobile e as setas do carrossel de depoimentos, que continuam funcionando normalmente.

### 5. Preconnect ao CDN

```html
<link rel="preconnect" href="https://cdn.jsdelivr.net">
<link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin>
```

Sem essas linhas, o navegador só descobre que precisa se comunicar com o `cdn.jsdelivr.net` ao chegar na linha do Bootstrap. O `preconnect` antecipa a resolução de DNS e o handshake da conexão segura, e por isso precisa vir antes do recurso que se quer acelerar. São duas linhas porque o navegador abre tipos diferentes de conexão para recursos comuns e para recursos com regras de origem cruzada.

### 6. Minificação

Minificar significa remover quebras de linha, espaços, indentação e comentários, o que não afeta o comportamento no navegador. Foram gerados o `css/style.min.css`, que é o arquivo carregado pela página, e o `index.min.html`, mantido no repositório como evidência da minificação. O `index.min.html` não é servido porque o GitHub Pages entrega obrigatoriamente o `index.html` como página inicial.

Os arquivos originais foram mantidos lado a lado com os minificados, para que o código continue legível e editável.

Não há JavaScript próprio no projeto para minificar. O único JavaScript utilizado é o do Bootstrap, entregue pelo CDN já minificado.

---

## Gargalos Não Atacados

**Use efficient cache lifetimes (533 KiB).** O cache é uma instrução que o servidor envia junto com cada arquivo, informando ao navegador por quanto tempo ele pode guardá-lo localmente. Essa configuração é feita no servidor, e o GitHub Pages não permite personalizar esses cabeçalhos.

**Reduce unused CSS (30 KiB).** Ferramentas como o PurgeCSS varrem o HTML e removem as regras não utilizadas do Bootstrap, mas são arriscadas aqui. Classes aplicadas dinamicamente pelo JavaScript, como as que o Bootstrap adiciona ao abrir o menu ou ao trocar o slide do carrossel, não aparecem no HTML e podem ser removidas por engano. Diante do risco de quebrar o menu e o carrossel para um ganho de 30 KiB, optou-se por documentar o gargalo em vez de atacá-lo.

---

## Comparativo Antes e Depois

### Antes

![Relatório do Lighthouse antes das otimizações](relatorios/lighthouse-antes.png)

### Depois

![Relatório do Lighthouse depois das otimizações](relatorios/lighthouse-depois.png)

### Resultados

| Métrica | Antes | Depois | Variação |
|---|---|---|---|
| **Performance** | 🟠 83 | 🟢 **98** | **+15 pontos** |
| Accessibility | 🟠 80 | 🟠 80 | |
| Best Practices | 🟢 100 | 🟢 100 | |
| SEO | 🟢 91 | 🟢 91 | |
| FCP | 1,7 s | 1,7 s | |
| **LCP** | 🔴 **4,6 s** | 🟢 **2,0 s** | **−2,6 s (−56%)** |
| TBT | 0 ms | 0 ms | |
| CLS | 0 | 0 | |
| Speed Index | 1,7 s | 1,7 s | |

As três execuções do "depois" resultaram em 98, 99 e 98. A rodada oficial é a de nota 98, com FCP de 1,7 s e LCP de 2,0 s, por corresponder à mediana em todas as métricas.

### Evolução dos gargalos

| Gargalo | Antes | Depois |
|---|---|---|
| Improve image delivery | 366 KiB | 8 KiB |
| Use efficient cache lifetimes | 533 KiB | 118 KiB |
| Render-blocking requests | 800 ms | 830 ms |
| Reduce unused CSS | 30 KiB | 30 KiB |
| Imagens sem `width` e `height` | apontado | resolvido |
| Auditorias aprovadas | 19 | 21 |

### Comentários sobre os resultados

**O LCP foi o maior ganho.** A queda de 4,6 s para 2,0 s tirou a métrica da faixa vermelha e foi o que puxou a nota de Performance, já que o LCP tem o maior peso no cálculo. O responsável direto foi o banner, que passou de 181 KB para 94,7 KB.

**O cache melhorou sem nenhuma mudança de servidor.** A economia estimada caiu de 533 para 118 KiB. Isso não veio de uma configuração nova: como os arquivos guardados em cache passaram a ser muito menores, o desperdício apontado pelo Lighthouse encolheu junto.

**O preconnect não produziu ganho mensurável.** O gargalo permaneceu praticamente igual, indo de 800 ms para 830 ms, o que está dentro da variação normal entre execuções. O que realmente bloqueia a renderização nesta página é o download do CSS do Bootstrap, e não o tempo de estabelecer a conexão, sendo que o `preconnect` antecipa apenas a conexão. A técnica foi mantida por ser correta e não ter custo, mas resolver esse gargalo exigiria mudanças mais profundas, como embutir o CSS crítico diretamente na página.

**As demais categorias não mudaram.** Accessibility, Best Practices e SEO não eram alvo desta tarefa, que tratava especificamente de performance.

Os relatórios completos estão na pasta `relatorios/`, em PDF e imagem.

---

## Contato

- GitHub — https://github.com/chryspenalber
- LinkedIn — https://www.linkedin.com/in/chrystiana-penalber/

---
[Versão em Português](#portugues) 
<a id="english"></a>

### English Version

# Barbearia Estilo Livre — Web Performance Optimization
**Project developed by Chrys Penalber**

Performance optimization of an existing front-end project, measured before and after using **Lighthouse** (Chrome DevTools). Project developed for the **Front-end Engineering course at EBAC**.

The Performance score rose from **83 to 98** and the LCP dropped from **4.6 s to 2.0 s**.

---

## Goals

- Measure the project's initial performance and identify its bottlenecks.
- Convert and resize images to modern formats.
- Apply minification to the HTML and CSS files.
- Remove unused code.
- Replace libraries with leaner versions where applicable.
- Measure again and document the comparison.

---

## Links

- **GitHub Repository:** *https://github.com/chryspenalber/tarefa-26-performance*
- **Live Site:** *https://chryspenalber.github.io/tarefa-26-performance/*
- **Original project:** *https://github.com/chryspenalber/tarefa-14-bootstrap*

---

## Project Description

Institutional website for a fictional barbershop, **Barbearia Estilo Livre**. It is a single page built with **Bootstrap 5.3.3** loaded from a CDN, composed of a header with a responsive menu, a hero banner, a services section with three cards, a testimonials carousel and a footer.

The project was originally developed in task 14 of the course. For this assignment, the code was copied to a new repository, keeping the original intact as a reference.

---

## Project Structure

```text
tarefa-26-performance/
│
├── css/
│   ├── style.css              original, editable
│   └── style.min.css          minified (loaded by the page)
│
├── img/
│   ├── logo.webp
│   ├── banner.webp
│   ├── corte.webp
│   ├── barba.webp
│   └── hidratacao.webp
│
├── relatorios/
│   ├── lighthouse-antes.pdf
│   ├── lighthouse-antes.png
│   ├── lighthouse-depois.pdf
│   └── lighthouse-depois.png
│
├── index.html                 served file
├── index.min.html             minified
└── README.md
```

---

## Technologies and Tools

- HTML5
- CSS3
- Bootstrap 5.3.3
- Lighthouse 13.4.0
- Chrome DevTools
- Squoosh (image conversion and resizing)
- Minify, a VS Code extension (minification)
- GitHub Pages

---

## Bottlenecks Identified

### Methodology

To keep the comparison fair, the before and after measurements followed exactly the same conditions:

- Lighthouse 13.4.0, **Mobile** mode with an emulated Moto G Power and Slow 4G throttling.
- Incognito window, with DevTools docked in the same window as the site.
- Measurements taken on the site published to GitHub Pages, never on `file://`.
- Three runs each, using the **median**, since the Lighthouse score fluctuates between runs.

### Initial scores

| Category | Score |
|---|---|
| Performance | 🟠 83 |
| Accessibility | 🟠 80 |
| Best Practices | 🟢 100 |
| SEO | 🟢 91 |

**Metrics:** FCP 1.7 s · **LCP 4.6 s** 🔴 · TBT 0 ms · CLS 0

The **LCP (Largest Contentful Paint)** was the main problem. It measures how long it takes for the largest visible element on the screen to finish loading, which on this page is the background banner. At 4.6 seconds, it was the only metric in the red range.

### Issues reported by the audit

| Bottleneck | Estimated savings | Action |
|---|---|---|
| Improve image delivery | 366 KiB | ✅ Addressed |
| Use efficient cache lifetimes | 533 KiB | ⚠️ Not addressed |
| Render-blocking requests | 800 ms | ✅ Partially addressed |
| Reduce unused CSS | 30 KiB | ⚠️ Not addressed |
| Images without `width` and `height` | | ✅ Addressed |
| Images without `loading="lazy"` | | ✅ Addressed |
| Declared but unapplied style rule | | ✅ Addressed |
| Library shipping an unused module | | ✅ Addressed |

---

## Improvements Applied

### 1. Image conversion to WebP

All images were converted to **WebP** at quality 75 (the banner at 65) and resized to the dimensions they are actually displayed at: the logo to 100 px wide, the banner to 1200 px and corte to 700 px. The barba and hidratacao images were already small and kept their original size.

| File | Before | After | Reduction |
|---|---|---|---|
| `logo.png` → `logo.webp` | 320 KB | 2.43 KB | **99.2%** |
| `banner.jpg` → `banner.webp` | 181 KB | 94.7 KB | 48% |
| `corte.jpg` → `corte.webp` | 63 KB | 21 KB | 67% |
| `barba.jpg` → `barba.webp` | 6 KB | 5.21 KB | 13% |
| `hidratacao.jpg` → `hidratacao.webp` | 6 KB | 5.70 KB | 5% |
| **TOTAL** | **576 KB** | **129 KB** | **78%** |

**The logo case.** The `logo.png` file was 1074×1076 pixels and was displayed with `width="50"`. That meant 320 KB downloaded to draw a 50 pixel icon, since the browser had to load the entire image and only then scale it down. On its own, the logo accounted for more than half of the site's total image weight.

### 2. Explicit dimensions and lazy loading

```html
<img src="img/corte.webp" alt="Corte de Cabelo" width="700" height="467" loading="lazy">
```

The `width` and `height` attributes let the browser reserve space for the image before it loads, preventing content from shifting on screen.

The `loading="lazy"` attribute was applied to the three service card images, which sit below the fold and are only downloaded when the user scrolls near them. The logo was deliberately left without `lazy`, since it appears at the top: applying lazy loading to an immediately visible element would delay rendering and hurt the score.

### 3. Removal of unused code

The `.home__title` rule was removed from `style.css`. No element in the HTML used that class, since the banner's `<h1>` uses the `display-3 fw-bold` classes from Bootstrap itself. After the removal the heading looked exactly the same, confirming it was dead code.

### 4. Switching to a leaner library build

```diff
- <script src=".../bootstrap.bundle.min.js"></script>
+ <script src=".../bootstrap.min.js"></script>
```

The `bundle` suffix indicates a package that combines Bootstrap's JavaScript with **Popper.js**, which is only required for tooltips, dropdowns and popovers. None of those components exist on this page.

After the change, the mobile hamburger menu and the testimonials carousel arrows were tested and still work normally.

### 5. Preconnect to the CDN

```html
<link rel="preconnect" href="https://cdn.jsdelivr.net">
<link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin>
```

Without these lines, the browser only finds out it needs to talk to `cdn.jsdelivr.net` when it reaches the Bootstrap line. The `preconnect` hint brings the DNS resolution and the secure connection handshake forward, which is why it must come before the resource being accelerated. There are two lines because the browser opens different connection types for regular resources and for resources with cross-origin rules.

### 6. Minification

Minifying means removing line breaks, whitespace, indentation and comments, none of which affects browser behaviour. Two files were generated: `css/style.min.css`, which is the file loaded by the page, and `index.min.html`, kept in the repository as evidence of the minification. The `index.min.html` file is not served because GitHub Pages always delivers `index.html` as the home page.

The original files were kept alongside the minified ones so the code stays readable and editable.

There is no custom JavaScript in the project to minify. The only JavaScript used is Bootstrap's, delivered by the CDN already minified.

---

## Bottlenecks Not Addressed

**Use efficient cache lifetimes (533 KiB).** Caching is an instruction the server sends along with each file, telling the browser how long it may keep it locally. This is configured on the server, and GitHub Pages does not allow custom cache headers.

**Reduce unused CSS (30 KiB).** Tools such as PurgeCSS scan the HTML and strip out unused Bootstrap rules, but they are risky here. Classes applied dynamically by JavaScript, such as the ones Bootstrap adds when opening the menu or switching a carousel slide, do not appear in the HTML and can be removed by mistake. Given the risk of breaking the menu and the carousel for a 30 KiB gain, the choice was to document the bottleneck rather than address it.

---

## Before and After Comparison

### Before

![Lighthouse report before the optimizations](relatorios/lighthouse-antes.png)

### After

![Lighthouse report after the optimizations](relatorios/lighthouse-depois.png)

### Results

| Metric | Before | After | Change |
|---|---|---|---|
| **Performance** | 🟠 83 | 🟢 **98** | **+15 points** |
| Accessibility | 🟠 80 | 🟠 80 | |
| Best Practices | 🟢 100 | 🟢 100 | |
| SEO | 🟢 91 | 🟢 91 | |
| FCP | 1.7 s | 1.7 s | |
| **LCP** | 🔴 **4.6 s** | 🟢 **2.0 s** | **−2.6 s (−56%)** |
| TBT | 0 ms | 0 ms | |
| CLS | 0 | 0 | |
| Speed Index | 1.7 s | 1.7 s | |

The three "after" runs scored 98, 99 and 98. The official run is the one scoring 98, with an FCP of 1.7 s and an LCP of 2.0 s, as it matches the median across every metric.

### Bottleneck evolution

| Bottleneck | Before | After |
|---|---|---|
| Improve image delivery | 366 KiB | 8 KiB |
| Use efficient cache lifetimes | 533 KiB | 118 KiB |
| Render-blocking requests | 800 ms | 830 ms |
| Reduce unused CSS | 30 KiB | 30 KiB |
| Images without `width` and `height` | reported | resolved |
| Passed audits | 19 | 21 |

### Comments on the results

**The LCP was the biggest win.** Dropping from 4.6 s to 2.0 s pulled the metric out of the red range and drove the Performance score up, since the LCP carries the most weight in the calculation. The banner was directly responsible, going from 181 KB to 94.7 KB.

**Caching improved with no server changes.** The estimated savings fell from 533 to 118 KiB. This did not come from a new configuration: since the files stored in cache became much smaller, the waste reported by Lighthouse shrank along with them.

**Preconnect produced no measurable gain.** The bottleneck stayed essentially the same, going from 800 ms to 830 ms, which falls within the normal variation between runs. What actually blocks rendering on this page is the download of Bootstrap's CSS, not the time spent establishing the connection, and `preconnect` only brings the connection forward. The technique was kept because it is correct and costs nothing, but solving this bottleneck would require deeper changes, such as inlining the critical CSS directly into the page.

**The remaining categories did not change.** Accessibility, Best Practices and SEO were not targets of this assignment, which dealt specifically with performance.

The complete reports are available in the `relatorios/` folder, in PDF and image format.

---

## Contato

- GitHub — https://github.com/chryspenalber
- LinkedIn — https://www.linkedin.com/in/chrystiana-penalber/