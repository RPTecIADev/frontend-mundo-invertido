<p align="center">
    <img width="300" src="https://micheleambrosio.github.io/semana-frontend-mundo-invertido/assets/images/banner/logo.svg">
</p>

<div align="center">
  <h1>🙃 Mundo Invertido | Landing Page Temática</h1>
  <p>
    <strong>Experiência imersiva e interativa inspirada no universo de Stranger Things, com alternância dinâmica de temas e trilha sonora personalizada.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
    <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
    <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
    <img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
  </p>
</div>

---

## 💻 Sobre o Projeto

Este projeto foi desenvolvido originalmente durante a **Semana Front-end da DIO (Digital Innovation One)** e customizado por mim para aprimorar conceitos de estruturação semântica, estilização avançada e manipulação dinâmica do DOM.

A aplicação simula a transição entre o mundo real (**Hawkins**) e o **Mundo Invertido**, alterando em tempo real a paleta de cores, a orientação de elementos visuais, a tipografia e a ambientação sonora da página.

---

## ✨ Funcionalidades & Customizações

* **Alternância Dinâmica de Mundos (`Light` / `Dark` Theme):** Troca instantânea de classes no `body` via JavaScript, invertendo o layout e a atmosfera da interface.
* **Trilha Sonora Personalizada:** Sistema de áudio dinâmico que adapta a música de fundo conforme o estado do mundo selecionado pelo usuário.
* **Integração com Banco de Dados:** Formulário funcional de inscrição para o *Clube de D&D* conectado ao **Firebase Firestore** para persistência de dados em tempo real.
* **Acessibilidade e Semântica:** Estruturação pensada para leitura fluida e navegação intuitiva entre seções.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica da landing page e tags multimídia (`<audio>`).
* **CSS3:** Variáveis CSS (`:root`), Flexbox, Grid Layout, animações e inversão visual de temas.
* **JavaScript (ES6+):** Manipulação do DOM, eventos de clique e controle dinâmico de reprodução de áudio.
* **Firebase:** Integração com Firestore para armazenamento das inscrições do formulário.

---

## 📂 Estrutura de Pastas

```text
frontend-mundo-invertido/
├── assets/
│   ├── css/          # Folhas de estilo e temas (normal e invertido)
│   ├── images/       # Banners, personagens e elementos gráficos
│   ├── js/           # Lógica de troca de tema, áudio e integração Firebase
│   └── musics/       # Arquivos de trilha sonora de cada dimensão
└── index.html        # Estrutura principal da aplicação

-------
Uma jornada para quem não tem medo do desconhecido. O caminho para o Mundo Invertido é incerto, repleto de obstáculos e perigos. Porém, a recompensa é grande: salvar Hawkings e o mundo todo das garras de Vecna. Você está preparado(a)? 

## ▶️ Semana Front-end
- [Live Dia 01](https://www.youtube.com/watch?v=FZgIQUDn8zo)
- [Live Dia 02](https://www.youtube.com/watch?v=WHbhgxJLbN4)
## 💻 Tecnologias
- HTML
- CSS
- JavaScript

## 💬 Assuntos abordados
- HTML
    - Estruturação da página 
    - Semântica
    - Acessibilidade
    - Web Scraping
    - SEO
- CSS
    - Posicionamentos
    - Pseudo-elementos
    - Pseudo-classes
    - Flexbox
    - Animações 
- JavaScript
    - Introdução ao JavaScript
    - Manipulação do DOM
    - Introdução ao Firebase
    - Integração com o Firebase

## 🎨 Variáveis do Tema CSS
```css
/*** VARIABLES & THEMES ***/

:root {
  --primary-color: #cf0f0f;
  --primary-color-contrast: #ffffff;
  --field-background-color: #000;
}

.light-theme {
  --page-background: linear-gradient(
    180deg,
    #ffffff 0%,
    #ffffff 65%,
    rgba(255, 255, 255, 0.75) 100%
  );
  --header-background-color: #e3e3e3;
  --highlight-color: #000000;
  --featured-font-family: "Archivo", sans-serif;
  --character-top-image-src: url("../images/characters/kids-on-the-bike.svg");
  --character-top-image-color: #ffffff;
  --character-bottom-image-src: url("../images/characters/inverted-world-monster.svg");
  --character-bottom-image-color: #e5e5e5;
  --background-lamp-image: url("../images/backgrounds/lamps.png");
  --footer-background-color: #b5bbbf;
}

.dark-theme {
  --page-background: linear-gradient(
    180deg,
    #050000 0%,
    #130404 65%,
    rgba(19, 1, 1, 0.75) 100%
  );
  --header-background-color: #220f0f;
  --highlight-color: #ffffff;
  --featured-font-family: "Rubik Glitch", sans-serif;
  --character-bottom-image-src: url("../images/characters/kids-on-the-bike.svg");
  --character-bottom-image-color: rgba(255, 255, 255, 0.1);
  --character-top-image-src: url("../images/characters/inverted-world-monster.svg");
  --character-top-image-color: #000;
  --background-lamp-image: url("../images/backgrounds/lamps-inverted.png");
  --footer-background-color: #000;
}
```
## 🔗 Links auxiliares

- [W3C - World Wide Web Consortium](http://w3c.org)
- [WAI - Web Acessibility Initiative](https://www.w3.org/WAI/)
- [WCAG 2](https://www.w3.org/WAI/WCAG21/quickref/) 
- [Figma](https://www.figma.com/file/I3Q42CcVUziRN3iMfTrbfb/Stranger-Things?node-id=0%3A1) 
- [Demo](https://micheleambrosio.github.io/semana-frontend-mundo-invertido/) 
## 🌎 Nossas redes sociais
<p>
    <img align=left margin=10 width=80 src="https://avatars.githubusercontent.com/u/16018277?v=4"/>
    <p>&nbsp&nbsp&nbspDiogo Medeiros Mainardes<br>
    &nbsp&nbsp&nbsp<a href="http://instagram.com/diogomainardes.dev">Instagram</a>&nbsp;|&nbsp;<a href="https://github.com/diogomainardes">GitHub</a>&nbsp;|&nbsp;<a href="https://www.linkedin.com/in/diogomainardes/">LinkedIn</a>&nbsp;|&nbsp;<a href="https://www.twitch.tv/dimmbr">Twitch</a></p>
</p>
<br/><br/>
<p>
    <img align=left margin=10 width=80 src="https://avatars.githubusercontent.com/u/55519539?v=4"/>
    <p>&nbsp&nbsp&nbspMichele Queiroz Ambrosio<br>
    &nbsp&nbsp&nbsp<a href="http://instagram.com/programi_">Instagram</a>&nbsp;|&nbsp;<a href="https://github.com/micheleambrosio">GitHub</a>&nbsp;|&nbsp;<a href="https://www.linkedin.com/in/michele-ambrosio-a4899661/">LinkedIn</a>&nbsp;|&nbsp;<a href="https://www.twitch.tv/michele_ambrosio">Twitch</a></p>
</p>
<br/><br/>
<p>
    <img align=left margin=10 width=80 src="https://avatars.githubusercontent.com/u/3266640?v=4"/>
    <p>&nbsp&nbsp&nbspRenan Johannsen de Paula <br>
    &nbsp&nbsp&nbsp<a href="https://github.com/RenanJPaula">GitHub</a>&nbsp;|&nbsp;
    <a href="https://www.linkedin.com/in/renanjpaula/">LinkedIn</a>
    </p>
</p>
