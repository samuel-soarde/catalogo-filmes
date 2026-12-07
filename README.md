# 🎬 Catálogo de Filmes — Filmes em Cartaz

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Metodologia BEM](https://img.shields.io/badge/CSS-BEM-000000?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em **Desenvolvimento de Sistemas**, com foco na construção de interfaces web sólidas, acessíveis e bem estruturadas.

Meu objetivo principal ao criar este catálogo de filmes foi consolidar os fundamentos do desenvolvimento front-end: estruturar dados tabulares complexos com **HTML semântico**, aplicar boas práticas de **acessibilidade na web** e organizar a estilização de forma escalável utilizando a **metodologia BEM** junto a um **Design System** baseado em variáveis CSS.

---

## 2. O que o Projeto Faz

A aplicação exibe uma vitrine de filmes organizados em duas seções principais: **Filmes em Cartaz** e **Próximos Lançamentos**.

Para cada título listado na tabela, o usuário encontra:
* **Cartaz oficial** do filme com descrição visual detalhada;
* **Título e Sinopse** completa da obra;
* **Trailer integrado** diretamente na página via YouTube;
* **Elenco principal**, **data de lançamento** e **período previsto em cartaz**;
* **Player de áudio integrado** com a narração da sinopse transcrita por Inteligência Artificial, permitindo que o visitante ouça o resumo do filme.

---

## 3. Tecnologias e Tomada de Decisão

* **HTML5**
* **CSS3** (Design System com Variáveis CSS, Reset CSS e Metodologia BEM)
* **Git & GitHub** (Versionamento com Conventional Commits)

### Por que construir com base nativa (sem frameworks)?
Optei por desenvolver este projeto utilizando apenas **HTML5 e CSS3 puros** de forma intencional. Antes de abstrair problemas com frameworks ou bibliotecas externas, acredito que é essencial dominar como o navegador interpreta a estrutura do documento, a cascata de estilos e a semântica nativa. 

Essa abordagem garante um código **leve, de carregamento instantâneo, zero dependências** e fácil de manter, demonstrando na prática a separação de responsabilidades entre estrutura (`index.html`), arquitetura de estilos (`reset.css`, `design-system.css`, `style.css`) e ativos de mídia (`src/img` e `src/audio`).

---

## 4. Boas Práticas (HTML Semântico e Acessibilidade)

Durante o desenvolvimento, priorizei a qualidade do código pensando tanto em **SEO (otimização para mecanismos de busca)** quanto em **Acessibilidade Web (WCAG)**:

* **HTML Semântico:** Utilizei tags estruturais como `<header>`, `<main>` e `<section>` para delimitar claramente cada área da página. Na organização dos dados, empreguei a estrutura completa de tabelas (`<table>`, `<caption>`, `<thead>`, `<tbody>`, `<th>`, `<td>`) utilizando o atributo **`scope="col"`** nos cabeçalhos para associar cada coluna aos seus respectivos dados. Além disso, configurei a tag `<meta name="description">` e textos alternativos (`alt`) descritivos em todos os cartazes.
* **Acessibilidade com `aria-label` e `aria-labelledby`:** Além de identificar o cabeçalho principal com `aria-label`, apliquei o atributo de forma descritiva em cada player de vídeo (`<iframe>`) e de áudio (`<audio>`) (ex.: *"Ver o trailer de Eu Sou o Rocky"* e *"Ouvir sinopse de Entrando Numa Grande Fria"*), garantindo que leitores de tela informem exatamente qual mídia será reproduzida. Também conectei cada `<section>` à legenda da sua respectiva tabela usando **`aria-labelledby`** (`id="em-cartaz"` e `id="lancamentos"`), criando uma navegação estruturada e acessível.

---

## 5. Como Executar Localmente

Você pode visualizar este projeto na sua máquina seguindo os passos abaixo:

## 5. Como Executar Localmente

Você pode visualizar este projeto na sua máquina seguindo os passos abaixo:

### Passo 1: Acessar a Área de Trabalho e clonar o repositório
Abra o terminal (Prompt de Comando, PowerShell ou Git Bash), navegue até a sua Área de Trabalho e clone o projeto:

```bash
cd ~/Desktop
git clone [https://github.com/samuel-soarde/catalogo-filmes.git](https://github.com/samuel-soarde/catalogo-filmes.git)
```
*(Dica: no Windows, você também pode abrir a Área de Trabalho, clicar com o botão direito em um espaço vazio, selecionar **"Abrir no Terminal"** e rodar apenas o comando `git clone`.)*

### Passo 2: Abrir o projeto no VS Code
Entre na pasta do projeto e abra-o no Visual Studio Code:
```bash
cd catalogo-filmes
code .
```

### Passo 3: Executar com a extensão Live Server
Para garantir o carregamento correto dos estilos, imagens e áudios, execute o projeto utilizando um servidor local no VS Code:
1. Abra o VS Code e clique no ícone de **Extensões** na barra lateral esquerda (ou pressione `Ctrl + Shift + X`).
2. Na barra de pesquisa, digite **Live Server** (desenvolvido por *Ritwick Dey*) e clique em **Instalar**.
3. Com o arquivo `index.html` aberto, clique no botão **"Go Live"** no canto inferior direito da janela do VS Code (ou clique com o botão direito no código e selecione **"Open with Live Server"**).
4. O projeto será aberto automaticamente no seu navegador padrão.

---

## 6. Contato

Fique à vontade para entrar em contato comigo ou acompanhar meus outros projetos:

* **GitHub:** [github.com/samuel-soarde](https://github.com/samuel-soarde)
* **LinkedIn:** [linkedin.com/in/seu-perfil-aqui](https://www.linkedin.com/)