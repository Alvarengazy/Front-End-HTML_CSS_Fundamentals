::: {align="center"}
# 🌐 Front-End --- HTML & CSS Fundamentals

**Structure the content. Style the experience. Build solid
foundations.**

A practical introduction to HTML and CSS, focused on semantic structure,
visual presentation, and responsive design.

Um estudo prático de HTML e CSS, com foco em estrutura semântica,
apresentação visual e design responsivo.

![HTML](https://img.shields.io/badge/HTML5-Completed-E34F26)
![CSS](https://img.shields.io/badge/CSS3-Completed-1572B6)
![Front-End](https://img.shields.io/badge/Area-Front--End-61DAFB)
![Documentation](https://img.shields.io/badge/Documentation-Bilingual-blue)

[English](#-english) · [Português](#-português) · [Roadmap](#-roadmap) ·
[Project Structure](#-project-structure)
:::

------------------------------------------------------------------------

```{=html}
<details open>
```
```{=html}
<summary>
```
```{=html}
<h2>
```
🇺🇸 English
```{=html}
</h2>
```
```{=html}
</summary>
```
## 📌 About the project

This repository documents the first stages of my Front-End development
studies, covering HTML5 and CSS3.

The goal is to understand how web pages are structured, how semantic
HTML gives meaning to content, and how CSS controls visual presentation
and layout.

The practical project is a personal learning page built with HTML and
styled with CSS. It brings together the concepts studied throughout
these stages.

## 📚 What you will find here

### HTML

-   **Document structure** --- understanding the basic structure of an
    HTML document.
-   **Headings and paragraphs** --- organizing content with heading
    levels and paragraphs.
-   **Attributes** --- using `id`, `class`, `href`, `src`, `alt`, and
    other attributes.
-   **Lists** --- organizing information with unordered lists and list
    items.
-   **Links and navigation** --- creating external links and navigation
    between page sections.
-   **Semantic HTML** --- structuring content with `header`, `nav`,
    `main`, `section`, and `footer`.
-   **Images** --- embedding images and understanding alternative text.
-   **Forms** --- structuring user input with `form`, `label`, `input`,
    `textarea`, and `button`.
-   **Tables** --- organizing structured information with `table`,
    `thead`, `tbody`, `tr`, `th`, and `td`.

### CSS

-   **CSS fundamentals** --- understanding selectors, declarations,
    properties, and values.
-   **Selectors** --- targeting elements with element, class, and ID
    selectors.
-   **Cascade, specificity, and inheritance** --- understanding how CSS
    declarations are applied.
-   **Colors and typography** --- controlling colors, font families,
    sizes, weights, and line spacing.
-   **Box Model** --- working with content, padding, borders, margins,
    and element sizing.
-   **Display and layout** --- understanding how elements participate in
    page layout.
-   **Flexbox** --- arranging and spacing elements in flexible layouts.
-   **Pseudo-classes and pseudo-elements** --- styling interaction
    states and parts of elements.
-   **Responsive design** --- adapting the layout to smaller screens
    with media queries.
-   **Practical styling** --- applying CSS to build a consistent visual
    identity for the learning page.

## 🧱 1. HTML structure

An HTML document follows a basic structure:

``` html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
  </head>
  <body>
    <h1>Hello, World!</h1>
    <p>My first HTML page.</p>
  </body>
</html>
```

-   `<!doctype html>` declares the HTML document type.
-   `<html>` is the root element.
-   `<head>` contains document metadata.
-   `<body>` contains the visible page content.

## 🎨 2. CSS structure

CSS applies visual rules to HTML elements:

``` css
selector {
  property: value;
}
```

-   **Selector** identifies the elements to be styled.
-   **Property** identifies what will be changed.
-   **Value** defines how the property will be applied.

CSS is kept in an external stylesheet, linked from the HTML document:

``` html
<link rel="stylesheet" href="css/style.css" />
```

## 🧭 3. Semantic HTML

Semantic elements describe the purpose of each part of a page.

``` html
<header>
  <h1>My First Page</h1>
  <nav>
    <a href="#content">Content</a>
  </nav>
</header>

<main>
  <section id="content">
    <h2>Learning Front-End</h2>
    <p>Studying web development.</p>
  </section>
</main>

<footer>
  <p>Made with consistency.</p>
</footer>
```

-   `header` defines a header area.
-   `nav` identifies a navigation area.
-   `main` contains the main content.
-   `section` groups related content.
-   `footer` defines a footer area.

## 📱 4. Layout and responsiveness

CSS controls spacing, dimensions, alignment, and how the page adapts to
different screen sizes.

For example, Flexbox can organize elements in a row and allow them to
wrap when necessary:

``` css
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}
```

Media queries apply styles according to the available viewport:

``` css
@media (max-width: 600px) {
  main {
    width: 92%;
  }
}
```

## 📝 5. Forms and tables

HTML provides elements for structured data entry and tabular
information.

Forms can organize fields with `form`, `label`, `input`, and `textarea`.
Tables can organize information with `table`, `thead`, `tbody`, `tr`,
`th`, and `td`.

The form in this project is structural. Sending and processing data
requires additional functionality, such as a back-end service.

```{=html}
</details>
```

------------------------------------------------------------------------

```{=html}
<details open>
```
```{=html}
<summary>
```
```{=html}
<h2>
```
🇧🇷 Português
```{=html}
</h2>
```
```{=html}
</summary>
```
## 📌 Sobre o projeto

Este repositório documenta as primeiras etapas dos meus estudos de
desenvolvimento Front-end, abrangendo HTML5 e CSS3.

O objetivo é compreender como páginas Web são estruturadas, como o HTML
semântico atribui significado ao conteúdo e como o CSS controla a
apresentação visual e o layout.

O projeto prático consiste em uma página pessoal de estudos construída
com HTML e estilizada com CSS. Ela reúne os conceitos praticados durante
essas etapas.

## 📚 O que você encontrará aqui

### HTML

-   **Estrutura do documento** --- compreensão da estrutura básica de um
    documento HTML.
-   **Títulos e parágrafos** --- organização do conteúdo com níveis de
    títulos e parágrafos.
-   **Atributos** --- utilização de `id`, `class`, `href`, `src`, `alt`
    e outros atributos.
-   **Listas** --- organização de informações com listas não ordenadas e
    itens.
-   **Links e navegação** --- criação de links externos e navegação
    entre seções da página.
-   **HTML semântico** --- organização do conteúdo com `header`, `nav`,
    `main`, `section` e `footer`.
-   **Imagens** --- incorporação de imagens e compreensão do texto
    alternativo.
-   **Formulários** --- estruturação de campos com `form`, `label`,
    `input`, `textarea` e `button`.
-   **Tabelas** --- organização de informações estruturadas com `table`,
    `thead`, `tbody`, `tr`, `th` e `td`.

### CSS

-   **Fundamentos de CSS** --- compreensão de seletores, declarações,
    propriedades e valores.
-   **Seletores** --- seleção de elementos por tag, classe e
    identificador.
-   **Cascata, especificidade e herança** --- compreensão de como as
    regras CSS são aplicadas.
-   **Cores e tipografia** --- controle de cores, famílias tipográficas,
    tamanhos, pesos e espaçamento entre linhas.
-   **Box Model** --- trabalho com conteúdo, padding, bordas, margens e
    dimensões dos elementos.
-   **Display e layout** --- compreensão de como os elementos participam
    da organização da página.
-   **Flexbox** --- organização e espaçamento de elementos em layouts
    flexíveis.
-   **Pseudo-classes e pseudo-elementos** --- estilização de estados de
    interação e partes dos elementos.
-   **Design responsivo** --- adaptação do layout para telas menores com
    media queries.
-   **Estilização prática** --- aplicação do CSS para construir uma
    identidade visual consistente na página de estudos.

## 🧱 1. Estrutura HTML

Um documento HTML segue uma estrutura básica:

``` html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Minha Primeira Página</title>
  </head>
  <body>
    <h1>Olá, mundo!</h1>
    <p>Minha primeira página HTML.</p>
  </body>
</html>
```

-   `<!doctype html>` declara o tipo do documento.
-   `<html>` é o elemento raiz.
-   `<head>` contém os metadados do documento.
-   `<body>` contém o conteúdo visível da página.

## 🎨 2. Estrutura CSS

O CSS aplica regras visuais aos elementos HTML:

``` css
seletor {
  propriedade: valor;
}
```

-   **Seletor** identifica os elementos que receberão a estilização.
-   **Propriedade** identifica o que será alterado.
-   **Valor** define como a propriedade será aplicada.

O CSS fica em uma folha de estilos externa, conectada ao documento HTML:

``` html
<link rel="stylesheet" href="css/style.css" />
```

## 🧭 3. HTML semântico

Os elementos semânticos descrevem a finalidade de cada parte da página.

``` html
<header>
  <h1>Minha Primeira Página</h1>
  <nav>
    <a href="#conteudo">Conteúdo</a>
  </nav>
</header>

<main>
  <section id="conteudo">
    <h2>Aprendendo Front-End</h2>
    <p>Estudando desenvolvimento Web.</p>
  </section>
</main>

<footer>
  <p>Feito com consistência.</p>
</footer>
```

-   `header` define uma área de cabeçalho.
-   `nav` identifica uma área de navegação.
-   `main` contém o conteúdo principal.
-   `section` agrupa conteúdos relacionados.
-   `footer` define uma área de rodapé.

## 📱 4. Layout e responsividade

O CSS controla espaçamentos, dimensões, alinhamentos e a adaptação da
página a diferentes tamanhos de tela.

Por exemplo, o Flexbox pode organizar elementos em uma linha e permitir
que eles passem para a linha seguinte quando necessário:

``` css
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
}
```

As media queries aplicam estilos de acordo com a largura disponível da
tela:

``` css
@media (max-width: 600px) {
  main {
    width: 92%;
  }
}
```

## 📝 5. Formulários e tabelas

O HTML oferece elementos para estruturar a entrada de dados e
informações em formato tabular.

Formulários podem organizar campos com `form`, `label`, `input` e
`textarea`. Tabelas podem organizar informações com `table`, `thead`,
`tbody`, `tr`, `th` e `td`.

O formulário deste projeto é estrutural. O envio e processamento de
dados exigem funcionalidades adicionais, como um serviço de back-end.

```{=html}
</details>
```

------------------------------------------------------------------------

## 🗺️ Roadmap

### HTML Fundamentals / Fundamentos de HTML

-   [x] Understand the HTML document structure / Compreender a estrutura
    do documento HTML
-   [x] Use headings and paragraphs / Utilizar títulos e parágrafos
-   [x] Work with HTML attributes / Trabalhar com atributos HTML
-   [x] Create lists and links / Criar listas e links
-   [x] Implement semantic HTML / Implementar HTML semântico
-   [x] Add images and alternative text / Adicionar imagens e textos
    alternativos
-   [x] Build forms and form controls / Construir formulários e campos
-   [x] Create structured tables / Criar tabelas estruturadas
-   [x] Build a practical HTML page / Construir uma página prática com
    HTML

🏁 **HTML stage: Completed.** The planned HTML fundamentals have been
studied and practiced.

🏁 **Etapa de HTML: Concluída.** Os fundamentos de HTML planejados foram
estudados e praticados.

### CSS Fundamentals / Fundamentos de CSS

-   [x] Understand CSS syntax and selectors / Compreender a sintaxe e os
    seletores CSS
-   [x] Study cascade, specificity, and inheritance / Estudar cascata,
    especificidade e herança
-   [x] Work with colors and typography / Trabalhar com cores e
    tipografia
-   [x] Understand the Box Model / Compreender o Box Model
-   [x] Study display and layout fundamentals / Estudar fundamentos de
    display e layout
-   [x] Build layouts with Flexbox / Construir layouts com Flexbox
-   [x] Use pseudo-classes and pseudo-elements / Utilizar pseudo-classes
    e pseudo-elementos
-   [x] Apply responsive design / Aplicar design responsivo
-   [x] Style the practical HTML page / Estilizar a página prática em
    HTML

🏁 **CSS stage: Completed.** The studied CSS fundamentals have been
applied to the practical page.

🏁 **Etapa de CSS: Concluída.** Os fundamentos de CSS estudados foram
aplicados à página prática.

### Next stages / Próximas etapas

-   [ ] JavaScript --- Programming and interactivity / Programação e
    interatividade
-   [ ] DOM and browser events / DOM e eventos do navegador
-   [ ] HTTP and API integration / Integração com HTTP e APIs
-   [ ] UX/UI --- User experience and interface design / Experiência do
    usuário e design de interfaces

------------------------------------------------------------------------

## 📂 Project Structure

``` text
fundamentos-front-end/
├── README.md
├── index.html
├── css/
│   └── style.css
└── imagens/
    ├── 226777.png
    ├── Postgresql_elephant.svg.webp
    ├── HTML5_logo_and_wordmark.svg.webp
    └── 0bedd1a3-09b4-4bb0-b918-9e25e474e26f.png
```

### Project files / Arquivos do projeto

1.  `README.md` --- project documentation / documentação do projeto.
2.  `index.html` --- main HTML page / página principal em HTML.
3.  `css/style.css` --- stylesheet / folha de estilos.
4.  `imagens/` --- images used in the page / imagens utilizadas na
    página.

------------------------------------------------------------------------

::: {align="center"}
## 🧠 Philosophy

> Structure first. Meaning matters. Build with purpose.

> Primeiro a estrutura. O significado importa. Construa com propósito.

Made with ☕, curiosity, and consistency.

Feito com ☕, curiosidade e consistência.
:::
