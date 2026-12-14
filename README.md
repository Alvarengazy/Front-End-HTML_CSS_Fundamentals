<div align="center">

<h1>🌐 Front-End — HTML & CSS Fundamentals</h1>

<strong>Structure content. Style interfaces. Build solid foundations.</strong>

<p>A practical study of HTML5 and CSS3, focused on building accessible, organized, and responsive web interfaces.</p>
<p>Um estudo prático de HTML5 e CSS3, com foco na construção de interfaces Web acessíveis, organizadas e responsivas.</p>

<p>
  <img src="https://img.shields.io/badge/HTML5-Completed-E34F26" alt="HTML5 Completed">
  <img src="https://img.shields.io/badge/CSS3-Completed-1572B6" alt="CSS3 Completed">
  <img src="https://img.shields.io/badge/Area-Front--End-61DAFB" alt="Front-End">
  <img src="https://img.shields.io/badge/Documentation-Bilingual-blue" alt="Bilingual documentation">
</p>

<p>
  <a href="#-english">English</a> ·
  <a href="#-português">Português</a> ·
  <a href="#-roadmap">Roadmap</a> ·
  <a href="#-project-structure">Project Structure</a>
</p>

</div>

---

<details open>
<summary><h2>🇺🇸 English</h2></summary>

<div align="center">

<h2>About the project</h2>

<p>This repository documents the foundations of my Front-End studies, covering HTML5 and CSS3.</p>

<p>The goal is to understand how web pages are structured with semantic HTML and how CSS controls visual presentation, layout, and responsiveness.</p>

<p>The practical work is a personal learning page built with HTML and CSS, without JavaScript.</p>

<h2>What you will find here</h2>

<h3>HTML5</h3>

<p>Document structure and metadata · Semantic elements · Headings and text organization · Attributes, IDs, and classes · Links and in-page navigation · Lists · Images and alternative text · Forms and form controls · Tables and structured data</p>

<h3>CSS3</h3>

<p>External stylesheets · Selectors · Cascade, specificity, and inheritance · Colors and typography · Box Model · Display and layout · Flexbox · Pseudo-classes and pseudo-elements · Responsive design with media queries</p>

<h2>1. HTML document structure</h2>

<p>HTML defines the structure and meaning of the page content through elements and semantic organization.</p>

</div>

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Learning Page</title>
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

    <footer>
      <p>Learning through practice.</p>
    </footer>
  </body>
</html>
```

<div align="center">

<h2>2. CSS styling</h2>

<p>CSS controls how HTML elements are presented, including colors, typography, spacing, and layout.</p>

</div>

```css
/* GLOBAL BOX MODEL */
* {
  box-sizing: border-box;
}

/* PAGE TYPOGRAPHY AND COLORS */
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

/* CENTERED RESPONSIVE CONTENT */
main {
  width: min(1100px, 90%);
  margin: 0 auto;
}

/* FLEXIBLE NAVIGATION */
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

<div align="center">

<h2>3. Responsive layout</h2>

<p>Responsive design adapts the interface to different viewport sizes. Media queries allow styles to change when the available screen width changes.</p>

</div>

```css
@media (max-width: 600px) {
  main {
    width: 92%;
  }

  nav {
    flex-direction: column;
  }
}
```

<div align="center">

<h2>Practical scope</h2>

<p>The learning page uses HTML for content structure and CSS for visual presentation. JavaScript is intentionally outside the scope of this project.</p>

<p>The form is included as an HTML interface and demonstrates native form controls and validation attributes. It is not connected to a server-side endpoint for data processing.</p>

</div>

</details>

---

<details>
<summary><h2>🇧🇷 Português</h2></summary>

<div align="center">

<h2>Sobre o projeto</h2>

<p>Este repositório documenta os fundamentos dos meus estudos de Front-End, abrangendo HTML5 e CSS3.</p>

<p>O objetivo é compreender como páginas Web são estruturadas com HTML semântico e como o CSS controla a apresentação visual, o layout e a responsividade.</p>

<p>O trabalho prático consiste em uma página pessoal de estudos construída com HTML e CSS, sem JavaScript.</p>

<h2>O que você encontrará aqui</h2>

<h3>HTML5</h3>

<p>Estrutura do documento e metadados · Elementos semânticos · Títulos e organização de textos · Atributos, IDs e classes · Links e navegação interna · Listas · Imagens e textos alternativos · Formulários e campos · Tabelas e dados estruturados</p>

<h3>CSS3</h3>

<p>Folhas de estilo externas · Seletores · Cascata, especificidade e herança · Cores e tipografia · Box Model · Display e layout · Flexbox · Pseudo-classes e pseudo-elementos · Design responsivo com media queries</p>

<h2>1. Estrutura do documento HTML</h2>

<p>O HTML define a estrutura e o significado do conteúdo da página por meio de elementos e organização semântica.</p>

</div>

```html
<!doctype html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Minha Página de Estudos</title>
    <link rel="stylesheet" href="css/style.css" />
  </head>
  <body>
    <header>
      <h1>Minha página de estudos</h1>
    </header>

    <main>
      <section>
        <h2>Aprendendo Front-End</h2>
        <p>Construindo os fundamentos da Web.</p>
      </section>
    </main>

    <footer>
      <p>Aprendizado por meio da prática.</p>
    </footer>
  </body>
</html>
```

<div align="center">

<h2>2. Estilização CSS</h2>

<p>O CSS controla como os elementos HTML são apresentados, incluindo cores, tipografia, espaçamento e layout.</p>

</div>

```css
/* BOX MODEL GLOBAL */
* {
  box-sizing: border-box;
}

/* TIPOGRAFIA E CORES DA PÁGINA */
body {
  font-family: Arial, sans-serif;
  line-height: 1.6;
}

/* CONTEÚDO RESPONSIVO CENTRALIZADO */
main {
  width: min(1100px, 90%);
  margin: 0 auto;
}

/* NAVEGAÇÃO FLEXÍVEL */
nav {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}
```

<div align="center">

<h2>3. Layout responsivo</h2>

<p>O design responsivo adapta a interface a diferentes tamanhos de tela. As media queries permitem alterar os estilos conforme a largura disponível.</p>

</div>

```css
@media (max-width: 600px) {
  main {
    width: 92%;
  }

  nav {
    flex-direction: column;
  }
}
```

<div align="center">

<h2>Escopo prático</h2>

<p>A página de estudos utiliza HTML para estruturar o conteúdo e CSS para a apresentação visual. JavaScript está intencionalmente fora do escopo deste projeto.</p>

<p>O formulário é incluído como interface HTML e demonstra campos nativos e atributos de validação. Ele não está conectado a um destino no servidor para processamento dos dados.</p>

</div>

</details>

---

<div align="center">

<h2 id="-roadmap">🗺️ Roadmap</h2>

<table>
  <thead>
    <tr>
      <th align="center">Stage / Etapa</th>
      <th align="center">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center">HTML5 — Structure and semantics / Estrutura e semântica</td>
      <td align="center">✅ Completed / Concluído</td>
    </tr>
    <tr>
      <td align="center">CSS3 — Styling and responsive layouts / Estilização e layouts responsivos</td>
      <td align="center">✅ Completed / Concluído</td>
    </tr>
    <tr>
      <td align="center">JavaScript — Programming and interactivity / Programação e interatividade</td>
      <td align="center">⏳ Next / Próxima etapa</td>
    </tr>
    <tr>
      <td align="center">DOM and browser events / DOM e eventos do navegador</td>
      <td align="center">🔜 Future / Futuro</td>
    </tr>
    <tr>
      <td align="center">UX/UI — Usability and interface design / Usabilidade e design de interfaces</td>
      <td align="center">🔜 Future / Futuro</td>
    </tr>
  </tbody>
</table>

<h2 id="-project-structure">📁 Project Structure</h2>

</div>

```text
Front-End/
├── README.md
├── index.html
├── css/
│   └── style.css
└── images/
    └── (images used by the project)
```

<div align="center">

<h3>Main files / Arquivos principais</h3>

<p><code>README.md</code> — project documentation / documentação do projeto</p>
<p><code>index.html</code> — page structure / estrutura da página</p>
<p><code>css/style.css</code> — visual styles and responsive layout / estilos visuais e layout responsivo</p>
<p><code>images/</code> — images used by the page / imagens utilizadas pela página</p>

<hr>

<h2>🧠 Philosophy</h2>

<p><strong>Structure first. Meaning matters. Build with purpose.</strong></p>
<p><strong>Primeiro a estrutura. O significado importa. Construa com propósito.</strong></p>

<p>Made with ☕, curiosity, and consistency.</p>
<p>Feito com ☕, curiosidade e consistência.</p>

</div>
