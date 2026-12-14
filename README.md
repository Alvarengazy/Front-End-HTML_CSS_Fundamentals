::: {align="center"}
# 🌐 Front-End --- HTML & CSS Fundamentals

**Structure content. Style interfaces. Build solid foundations.**

A practical study of HTML5, CSS3, and the foundations of web interfaces.

Um estudo prático de HTML5, CSS3 e dos fundamentos das interfaces Web.

![HTML5](https://img.shields.io/badge/HTML5-Completed-E34F26)
![CSS3](https://img.shields.io/badge/CSS3-Completed-1572B6)
![Area](https://img.shields.io/badge/Area-Front--End-61DAFB)
![Documentation](https://img.shields.io/badge/Documentation-Bilingual-blue)

[English](#-english) · [Português](#-português) · [Roadmap](#-roadmap) ·
[Project Structure](#-project-structure)
:::

------------------------------------------------------------------------

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}🇺🇸 English`</strong>`{=html}
```{=html}
</summary>
```
## 📌 About the project

This repository documents the first stages of my Front-End development
studies, covering HTML5 and CSS3.

The goal is to understand how web pages are structured, how semantic
HTML gives meaning to content, and how CSS controls presentation,
layout, and responsiveness.

The practical project is a personal learning page built with HTML and
CSS, without JavaScript.

## 📚 What you will find here

### HTML5

-   Document structure and metadata.
-   Headings, paragraphs, and text organization.
-   Attributes, IDs, and classes.
-   Lists, links, and in-page navigation.
-   Semantic elements: `header`, `nav`, `main`, `section`, and `footer`.
-   Images and alternative text.
-   Forms and form controls.
-   Tables and structured data.

### CSS3

-   CSS syntax and external stylesheets.
-   Basic selectors, classes, and IDs.
-   Cascade, specificity, and inheritance.
-   Colors and typography.
-   Box Model: `content`, `padding`, `border`, and `margin`.
-   Display and layout fundamentals.
-   Flexbox.
-   Pseudo-classes and pseudo-elements.
-   Responsive design with media queries.
-   Visual styling and interaction states.

## 🧱 HTML structure

HTML defines the structure and meaning of the page content.

``` html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My First Page</title>
    <link rel="stylesheet" href="css/style.css" />
  </head>
  <body>
    <header>
      <h1>My learning page</h1>
    </header>

    <main>
      <section>
        <h2>Learning Front-End</h2>
        <p>Building the foundations of the Web.</p>
      </section>
    </main>
  </body>
</html>
```

## 🎨 CSS styling

CSS controls how HTML elements are displayed.

``` css
/* BASIC PAGE STYLING */
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

/* RESPONSIVE LAYOUT */
.container {
  width: min(1100px, 90%);
  margin: 0 auto;
}

/* FLEXIBLE ELEMENTS */
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

## 🧩 Practical scope

The page uses HTML for structure and CSS for visual presentation. It
does not use JavaScript.

The form is currently part of the page structure and visual layout; it
is not connected to a server-side processing endpoint.

```{=html}
</details>
```

------------------------------------------------------------------------

```{=html}
<details>
```
```{=html}
<summary>
```
`<strong>`{=html}🇧🇷 Português`</strong>`{=html}
```{=html}
</summary>
```
## 📌 Sobre o projeto

Este repositório documenta as primeiras etapas dos meus estudos de
desenvolvimento Front-end, abrangendo HTML5 e CSS3.

O objetivo é compreender como páginas Web são estruturadas, como o HTML
semântico atribui significado ao conteúdo e como o CSS controla a
apresentação visual, o layout e a responsividade.

O projeto prático consiste em uma página pessoal de estudos construída
com HTML e CSS, sem utilização de JavaScript.

## 📚 O que você encontrará aqui

### HTML5

-   Estrutura do documento e metadados.
-   Títulos, parágrafos e organização de textos.
-   Atributos, IDs e classes.
-   Listas, links e navegação interna.
-   Elementos semânticos: `header`, `nav`, `main`, `section` e `footer`.
-   Imagens e textos alternativos.
-   Formulários e campos.
-   Tabelas e dados estruturados.

### CSS3

-   Sintaxe CSS e folhas de estilo externas.
-   Seletores básicos, classes e IDs.
-   Cascata, especificidade e herança.
-   Cores e tipografia.
-   Box Model: `content`, `padding`, `border` e `margin`.
-   Fundamentos de exibição e layout.
-   Flexbox.
-   Pseudo-classes e pseudo-elementos.
-   Design responsivo com media queries.
-   Estilização visual e estados de interação.

## 🧱 Estrutura HTML

O HTML define a estrutura e o significado do conteúdo da página.

``` html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Minha Primeira Página</title>
    <link rel="stylesheet" href="css/style.css" />
  </head>
  <body>
    <header>
      <h1>Minha página de estudos</h1>
    </header>

    <main>
      <section>
        <h2>Aprendendo Front-end</h2>
        <p>Construindo os fundamentos da Web.</p>
      </section>
    </main>
  </body>
</html>
```

## 🎨 Estilização CSS

O CSS controla como os elementos HTML são apresentados visualmente.

``` css
/* ESTILIZAÇÃO BÁSICA DA PÁGINA */
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

/* LAYOUT RESPONSIVO */
.container {
  width: min(1100px, 90%);
  margin: 0 auto;
}

/* ELEMENTOS FLEXÍVEIS */
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

## 🧩 Escopo prático

A página utiliza HTML para a estrutura e CSS para a apresentação visual.
Não há utilização de JavaScript.

O formulário faz parte da estrutura e da apresentação visual da página;
ele ainda não está conectado a um destino no servidor para processamento
dos dados.

```{=html}
</details>
```

------------------------------------------------------------------------

## 🗺️ Roadmap

  -----------------------------------------------------------------------
  Stage / Etapa                       Status
  ----------------------------------- -----------------------------------
  HTML5 --- Structure and semantics / ✅ Completed / Concluído
  Estrutura e semântica               

  CSS3 --- Styling and responsive     ✅ Completed / Concluído
  layouts / Estilização e layouts     
  responsivos                         

  JavaScript --- Programming and      ⏳ Next / Próxima etapa
  interactivity / Programação e       
  interatividade                      

  DOM and browser events / DOM e      🔜 Future / Futuro
  eventos do navegador                

  HTTP and API integration /          🔜 Future / Futuro
  Integração com HTTP e APIs          

  UX/UI --- Usability and interface   🔜 Future / Futuro
  design / Usabilidade e design de    
  interfaces                          
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📂 Project Structure

``` text
fundamentos-front-end/
├── README.md
├── index.html
├── css/
│   └── style.css
└── imagens/
    └── (project images / imagens do projeto)
```

### Main files / Arquivos principais

1.  `README.md` --- project documentation / documentação do projeto.
2.  `index.html` --- main page structure / estrutura da página
    principal.
3.  `css/style.css` --- visual styles and responsive layout / estilos
    visuais e layout responsivo.
4.  `imagens/` --- images used by the page / imagens utilizadas pela
    página.

------------------------------------------------------------------------

::: {align="center"}
## 🧠 Philosophy

> Structure first. Meaning matters. Build with purpose.

> Primeiro a estrutura. O significado importa. Construa com propósito.

Made with ☕, curiosity, and consistency.

Feito com ☕, curiosidade e consistência.
:::
