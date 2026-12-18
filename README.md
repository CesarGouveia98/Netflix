# Netflix — Projeto I de Design Hipermédia

Protótipo de alta fidelidade em modelo SPA de uma aplicação de streaming inspirada no Netflix, desenvolvido individualmente sem recurso a JavaScript, com foco em design responsivo *mobile-first* e conformidade WCAG 2.

## 1. Introdução

Este projeto foi desenvolvido no âmbito da unidade curricular de **Design Hipermédia** (CTeSP em Tecnologias e Programação de Sistemas de Informação — Universidade da Madeira ) e representa parte da avaliação na UC. O objetivo consistiu em construir uma interface interativa de streaming SPA sem *Javascript*, recorrendo apenas a HTML5 e CSS3 nativos, preparada para avaliação no Monitor de Acessibilidade e respeitando a Grelha de Avaliação do enunciado.

## 2. Arquitetura (DOM e Estrutura)

A estrutura do documento segue uma abordagem semântica com `lang="pt-PT"` e divisão clara em marcos:

- **Acessibilidade inicial:** *skip link* (`#conteudo-principal`) antes do cabeçalho para salto direto ao conteúdo.
- **Cabeçalho (`<header>`) e navegação (`<nav>`):** logótipo, botões de ação com `popovertarget`, modais nativos (`<dialog popover>`) e menu de categorias ocultável baseado em `<details>`/`<summary>` com lista de ligações (`#series`, `#filmes`, `#curtas`, `#originais`, `#documentarios`).
- **Conteúdo principal (`<main>`):** artigo de destaque (*hero*), modais de detalhe com trailer incorporado, sinopse, ano e avaliação em estrelas CSS com texto alternativo, seguidos pela lista de secções/categorias (`.nav-list > ul > li`).
- **Rodapé (`<footer>`):** barra inferior flutuante (`.bottom-menu`) com acesso ao início, pesquisa e modal de configurações não funcionais (`<form>`, `<fieldset>`, `<legend>` e cinco *toggles* ON/OFF).

## 3. Metodologia

- **Abordagem *mobile-first*:** base definida a partir de `320px` com progressão através de *media queries* (`min-width`) e *container queries* (`@container`).
- **CSS moderno sem JS:** variáveis CSS (`--cor-*`, `--espaco-*`), seletores avançados (`:has()`, `:is()`, *nesting*), animações com `@keyframes` para o movimento horizontal das categorias e respeito por `prefers-reduced-motion`.
- **Commits,Push & Deployment:** Exportação de código ao Github, para criação de página com intuito de realizar a validação da página. 
- **Validação e testes:** verificação de contraste e acessibilidade no Monitor de Acessibilidade (evolução registada até à pontuação **10/10**), validação estrutural e testes manuais de navegação por teclado (`Tab`, `Enter`, `Espaço`), *reflow* a `320px` e zoom.
- ### Evidências da avaliação


<img width="425" height="797" alt="image" src="https://github.com/user-attachments/assets/0326510c-a1f3-4980-99d7-574c5274b510" />

#### obs: As imagens/print do progresso foram perdidas ao guardar junto com o relatório do acessmonitor

## 4. Desafios e Soluções
- **Proteção de Phishing:** Muitos navegadores, estão atribuindo proteção de páginas estranhas e os que resultavam eventualmente deixaram poder exibir a página ou poder usar a ferramenta para validar para esse mesmo navegador.
- **Extensão longa de código:** Com dificuldade de leitura extensa, recomendação de IA, converteu 1230 linhas em 300 linhas.
- **Semântica do código:** Dificuldades na estruturação da página, por falha de fechos, nome de variáveis errados, repetição de chamada de códigos em css e demais conflitos.
- **Contraste WCAG AA no Monitor de Acessibilidade:** identificação inicial de falhas de contraste (incluindo elementos internos de botões e estados secundários), resolvidas com ajustes de superfícies, gradientes e cores de texto até atingir 10/10.
- **Semântica do menu de categorias:** substituição de agrupamento ambíguo por lista de ligações dentro do `<nav>`, mantendo abertura/fecho sem JavaScript.
- **Comportamento a `320px` e centragem do rodapé:** contenção de larguras em *containers* e `overflow`, evitando que pistas animadas ou o rodapé fixo comprometessem o alinhamento em ecrãs estreitos.
- **Avaliação visual acessível:** implementação de estrelas renderizadas em CSS associadas a texto alternativo para leitores de ecrã.
- **Consistência de ficheiros e modais:** alinhamento da referência da folha de estilos no `<link>` com o ficheiro entregue e uso de atributos nativos de *popover* para dispensar JavaScript.
- **conflitos de observações:** consulta periódica de IA COPILOT  para averiguar as linhas códigos por vezes resultava sugestões de javascrip etc. 

## 5. Observações

- Os conteúdos exemplificativos (imagens, descrições e trailers) são usados exclusivamente para fins de prototipagem académica.
- Os vídeos e algumas imagens são repetidas.
- As opções da página de configurações são não funcionais a nível de persistência de dados, conforme o âmbito do protótipo.
- O pacote de entrega segue a nomenclatura `DH-NºAluno-Projeto1` e reúne o código, o link do repositório e os registos de teste (antes/depois).

## 6. Conclusão

O projeto demonstra que é possível construir uma interface de streaming responsiva, de Single Page Application, acessível e interativa recorrendo apenas a HTML5 e CSS3 nativos, conciliando estética, navegação por teclado e conformidade com o Monitor de Acessibilidade. A iteração contínua sobre o DOM e o CSS foi decisiva para estabilizar o *layout* *mobile-first*.

```[cite: 17, 18, 19]
