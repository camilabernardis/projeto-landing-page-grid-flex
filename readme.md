# 🏢 Agência XYZ — Responsive Landing Page with CSS Grid & Flexbox
*[Leia em Português](#-agência-xyz--landing-page-responsiva-com-css-grid-e-flexbox)*

![Status](https://img.shields.io/badge/Status-Completed-brightgreen)
![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue)
![Layout](https://img.shields.io/badge/CSS-Grid%20%26%20Flexbox-orange)
![Responsive](https://img.shields.io/badge/Design-Mobile%20%26%20Desktop-purple)

Interactive and responsive institutional landing page built for the fictional **Agência XYZ**, combining **CSS Grid** and **Flexbox** to structure macro layouts and align internal components seamlessly across desktop and mobile viewports.

[![Access live application](https://img.shields.io/badge/🌐_Access_live_project-8257e5?style=for-the-badge&labelColor=1a1a1a)](https://camilabernardis.github.io/projeto-landing-page-grid-flex/)

---

## 📸 Application Preview

<p align="center">
  <img src="src/images/Desktop.png" alt="Landing Page Desktop View" width="65%">
  <img src="src/images/Mobile.png" alt="Landing Page Mobile View" width="25%">
</p>

> *System screens: Full-width desktop layout structured with CSS Grid and adaptive mobile layout with responsive navigation menu.*

---

## 📊 Project Impact & Metrics

- **Dual-Layout Mastery:** Combines **CSS Grid** for two-dimensional macro page architecture and **Flexbox** for one-dimensional component alignment without relying on external CSS frameworks.
- **Zero Friction (No-Install):** Pure static web architecture that runs immediately in any modern browser without build steps or dependencies.
- **Modular CSS Architecture:** Styles split into 5 dedicated stylesheets (`reset.css`, `variables.css`, `style.css`, `menu.css`, and `font-awesome.css`) for clean separation of concerns.
- **Zero Infrastructure Cost:** 100% *client-side* project hosted on GitHub Pages with native **HTTPS** support.

---

## 🧩 Context & Problem Solved

Building modern institutional websites requires balancing complex multi-section page grids with flexible internal alignment (navigation bars, call-to-action cards, and footers) while ensuring smooth adaptation from ultra-wide monitors (`1920px`) down to smartphone screens.

**The Solution:** Developed during the **[Dev em Dobro](https://www.devemdobro.com/)** extension course, this landing page solves layout scalability by defining a global max-width variable (`:root` in `variables.css`), structuring the main sections and image gallery with CSS Grid, and isolating responsive menu behaviors into a dedicated stylesheet (`menu.css`).

---

## ✨ Key Features

- 🧭 **Responsive Navigation Menu:** Header navigation with quick links to *About*, *Services*, *Projects*, and *Contact*, adapting to a mobile-friendly menu on smaller screens.
- 🎯 **Hero & Institutional Sections:** Full-bleed hero banner and alternating content blocks with *"Learn more"* call-to-action links.
- 🛠️ **Services Grid:** Structured service showcase blocks paired with custom visual icons.
- 🖼️ **CSS Grid Image Gallery:** Responsive multi-column project gallery that reflows automatically across viewport breakpoints.
- 🔗 **Footer & Social Integration:** Clean footer navigation integrated with **Font Awesome** vector icons.

---

## 🛠️ Tech Stack & Workflow

- **Markup & Styling:** HTML5, CSS3 (Custom Properties / `:root` variables, CSS Grid, Flexbox)
- **Icons & Typography:** Font Awesome (`font-awesome.css` & local `webfonts`)
- **Architecture:** Modular CSS organization (`reset.css`, `variables.css`, `style.css`, `menu.css`)
- **Hosting & Version Control:** Git, GitHub, and GitHub Pages (HTTPS)

---

## 🧠 Technical Challenges Overcome (Troubleshooting)

1. **Combining Grid and Flexbox Effectively:** Deciding when to use two-dimensional grid tracks versus one-dimensional flex containers required structuring the outer page skeleton and photo gallery with **CSS Grid**, while delegating header links, text centering, and footer icon spacing to **Flexbox**.
2. **Viewport Scaling up to 1920px:** To prevent content from stretching awkwardly on ultra-wide monitors, a centralized CSS variable was configured in `variables.css` (`:root`) to cap the maximum container width consistently across all sections.
3. **CSS Modularization & Maintainability:** Separating browser normalization (`reset.css`), theme variables (`variables.css`), navigation rules (`menu.css`), and main layout styles (`style.css`) avoided stylesheet bloat and simplified responsive adjustments.

---

## 🚀 How to Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/camilabernardis/projeto-landing-page-grid-flex.git
   ```

2. Navigate to the project directory:
   ```bash
   cd projeto-landing-page-grid-flex
   ```

3. Open `index.html` directly in your browser, or start a local HTTP server:
   ```bash
   python3 -m http.server 8000
   ```

4. Open `http://localhost:8000` in your browser (if using the local server).

---

## 👩‍💻 Author

Developed by **Camila Bernardis** — Systems Analysis and Development Student (FATEC SJC)

---

# 🏢 Agência XYZ — Landing Page Responsiva com CSS Grid e Flexbox
*[Read in English](#-agência-xyz--responsive-landing-page-with-css-grid--flexbox)*

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue)
![Layout](https://img.shields.io/badge/CSS-Grid%20%26%20Flexbox-orange)
![Responsive](https://img.shields.io/badge/Design-Mobile%20%26%20Desktop-purple)

Landing page institucional interativa e responsiva desenvolvida para a **Agência XYZ**, combinando **CSS Grid** e **Flexbox** para estruturar o macro-layout e alinhar componentes internos de forma fluida entre telas desktop e mobile.

[![Acesse a aplicação ao vivo](https://img.shields.io/badge/🌐_Acessar_projeto_online-8257e5?style=for-the-badge&labelColor=1a1a1a)](https://camilabernardis.github.io/projeto-landing-page-grid-flex/)

---

## 📸 Preview da Aplicação

<p align="center">
  <img src="src/images/Desktop.png" alt="Landing Page - Versão Desktop" width="65%">
  <img src="src/images/Mobile.png" alt="Landing Page - Versão Mobile" width="25%">
</p>

> *Telas do sistema: Layout desktop estruturado com CSS Grid e versão mobile adaptativa com menu de navegação responsivo.*

---

## 📊 Impacto e Métricas do Projeto

- **Domínio de Layout Híbrido:** Combina **CSS Grid** para a arquitetura bidimensional da página e **Flexbox** para alinhamento unidimensional de elementos sem depender de frameworks CSS externos.
- **Zero Fricção (No-Install):** Arquitetura web estática pura que executa imediatamente em qualquer navegador moderno, sem etapas de build ou dependências.
- **Arquitetura CSS Modular:** Estilos divididos em 5 folhas dedicadas (`reset.css`, `variables.css`, `style.css`, `menu.css` e `font-awesome.css`) para separação clara de responsabilidades.
- **Custo Zero de Infraestrutura:** Projeto 100% *client-side* hospedado no GitHub Pages com suporte nativo a **HTTPS**.

---

## 🧩 Contexto e Problema Resolvido

Construir páginas institucionais modernas exige equilibrar grades complexas de múltiplas seções com alinhamentos internos flexíveis (menus de navegação, blocos de serviços e rodapés), garantindo adaptação fluida desde monitores ultra-wide (`1920px`) até telas de smartphones.

**A Solução:** Desenvolvida durante o curso de extensão do **[Dev em Dobro](https://www.devemdobro.com/)**, esta landing page resolve a escalabilidade do layout definindo uma variável global de largura máxima (`:root` em `variables.css`), estruturando as seções principais e a galeria de imagens com CSS Grid e isolando o comportamento responsivo do menu em um arquivo dedicado (`menu.css`).

---

## ✨ Funcionalidades Principais

- 🧭 **Menu de Navegação Responsivo:** Cabeçalho com links rápidos para *About*, *Services*, *Projects* e *Contact*, adaptando-se para menu mobile em telas menores.
- 🎯 **Seção Principal (Hero) e Blocos Institucionais:** Banner de destaque e seções alternadas com botões de ação *"Saiba mais"*.
- 🛠️ **Grade de Serviços:** Blocos estruturados apresentando os serviços da agência acompanhados de ícones visuais.
- 🖼️ **Galeria de Imagens em CSS Grid:** Galeria responsiva em múltiplas colunas que se reorganiza automaticamente conforme a largura da tela.
- 🔗 **Rodapé e Redes Sociais:** Navegação inferior integrada com ícones vetoriais do **Font Awesome**.

---

## 🛠️ Stack Tecnológica e Workflow

- **Marcação e Estilização:** HTML5, CSS3 (Variáveis CSS / `:root`, CSS Grid, Flexbox)
- **Ícones e Tipografia:** Font Awesome (`font-awesome.css` e `webfonts` locais)
- **Arquitetura:** Organização modular de CSS (`reset.css`, `variables.css`, `style.css`, `menu.css`)
- **Hospedagem e Versionamento:** Git, GitHub e GitHub Pages (HTTPS)

---

## 🧠 Desafios Técnicos Superados (Troubleshooting)

1. **Combinação Estratégica entre Grid e Flexbox:** Definir quando utilizar grades bidimensionais versus contêineres flexíveis exigiu estruturar o esqueleto da página e a galeria de fotos com **CSS Grid**, delegando o alinhamento do menu, textos e ícones do rodapé ao **Flexbox**.
2. **Controle de Escala até 1920px:** Para evitar que o conteúdo se esticasse excessivamente em monitores grandes, foi configurada uma variável CSS centralizada em `variables.css` (`:root`) limitando a largura máxima do contêiner em todas as seções.
3. **Modularização e Manutenibilidade do CSS:** Separar a normalização do navegador (`reset.css`), variáveis de tema (`variables.css`), regras de navegação (`menu.css`) e estilos principais (`style.css`) evitou arquivos monolíticos e facilitou os ajustes responsivos.

---

## 🚀 Como Executar Localmente

1. Clone o repositório:
   ```bash
   git clone https://github.com/camilabernardis/projeto-landing-page-grid-flex.git
   ```

2. Acesse o diretório:
   ```bash
   cd projeto-landing-page-grid-flex
   ```

3. Abra o arquivo `index.html` diretamente no navegador, ou inicie um servidor HTTP local:
   ```bash
   python3 -m http.server 8000
   ```

4. Abra `http://localhost:8000` no navegador (caso opte pelo servidor local).

---

## 👩‍💻 Autoria

Desenvolvido por **Camila Bernardis** — Analista e Desenvolvedora de Sistemas (FATEC SJC)
