# Documento Técnico – Portfólio Pessoal "Modern Dev Dark Mode"

**Projeto Integrador Final – Linguagem de Marcação (HTML5 e CSS3)**  
**Autor:** Gabriel Fachinello  
**Ano:** 2026

---

## 1. Identificação e objetivo do portfólio

Sou estudante de Desenvolvimento de Sistemas e tenho interesse em desenvolvimento web, bancos de dados e análise de dados. Este portfólio foi desenvolvido como Projeto Integrador Final da unidade curricular de Linguagem de Marcação, reunindo, em uma única página, informações pessoais, habilidades técnicas, interesses e projetos desenvolvidos durante o curso.

O objetivo do site é apresentar meu perfil profissional, demonstrar os conhecimentos adquiridos e servir como cartão de visitas digital para futuras oportunidades de estágio e emprego. Durante seu desenvolvimento, foram aplicados os recursos técnicos de CSS exigidos na disciplina.

O projeto utiliza HTML5 semântico (`header`, `nav`, `main`, `section`, `article` e `footer`), um arquivo externo de estilos (`css/style.css`) e JavaScript para o funcionamento do carrossel de projetos.

Os arquivos foram organizados nas pastas `css/`, `images/`, `fonts/` e `videos/`. A estrutura visual foi desenvolvida principalmente com CSS Grid e Flexbox.

## 2. Público-alvo

O portfólio foi desenvolvido considerando os seguintes públicos:

- **Recrutadores e gestores técnicos:** profissionais que buscam candidatos para estágios e oportunidades na área de tecnologia;
- **Professores e coordenadores do curso:** responsáveis por avaliar os conhecimentos e recursos técnicos aplicados no projeto;
- **Desenvolvedores e colegas:** pessoas interessadas em conhecer os projetos e trocar experiências relacionadas à programação.

Por isso, o site apresenta uma navegação simples, informações organizadas, links para os repositórios do GitHub, contato por e-mail e uma versão adaptada para impressão em PDF.

## 3. Justificativa das escolhas visuais

### 3.1 Conceito "Modern Dev Dark Mode"

A identidade visual do portfólio foi desenvolvida com base em interfaces modernas de tecnologia, utilizando um tema escuro com tons de verde e elementos inspirados no espaço.

O design também possui características do estilo Liquid Glass, como transparência, desfoque do fundo, bordas discretas e cantos arredondados.

Para complementar a identidade visual, foram adicionados elementos decorativos, como um fundo estrelado, um planeta com anéis e um terminal que apresenta informações sobre meu perfil profissional.

Esses elementos foram desenvolvidos utilizando recursos de HTML e CSS, incluindo gradientes, posicionamento, transformações e animações, sem a necessidade de imagens externas para sua composição.

### 3.2 Paleta de cores

| Cor | Valor | Formato | Utilização |
|---|---|---|---|
| Fundo escuro | `#080e0c` | HEX | Base da identidade visual |
| Verde-esmeralda | `rgb(52, 211, 153)` | RGB | Destaques, status e elementos interativos |
| Branco suave | `#f2f8f5` | HEX | Títulos e textos em destaque |
| Cinza esverdeado | `#a1b3aa` | HEX | Textos secundários e ícones |
| Vidro translúcido | `rgba(255, 255, 255, 0.05)` | RGBA | Fundo dos cards e painéis |
| Borda translúcida | `rgba(255, 255, 255, 0.12)` | RGBA | Delimitação dos elementos |
| Verde-escuro | `#10251c` | HEX | Gradiente do fundo |
| `currentColor` | Cor do elemento | Palavra-chave | Bordas, cursor do terminal e indicador de disponibilidade |

As principais cores foram declaradas como variáveis CSS no seletor `:root`, facilitando a manutenção e mantendo a consistência visual das páginas.

A escolha dos tons de verde busca transmitir uma identidade tecnológica, enquanto o fundo escuro valoriza os elementos em destaque.

### 3.3 Tipografia

Foram utilizadas duas fontes personalizadas:

- **Space Grotesk Bold:** utilizada nos títulos, possui características geométricas e modernas;
- **Inter Regular:** utilizada nos textos e descrições, proporcionando legibilidade e organização visual.

As duas fontes são armazenadas localmente na pasta `fonts/` e carregadas utilizando `@font-face`. Caso não sejam carregadas, o navegador utiliza uma fonte alternativa da família `sans-serif`.

### 3.4 Layout e responsividade

O menu de navegação utiliza `position: sticky`, permanecendo visível durante a rolagem da página.

A seção inicial ocupa, no mínimo, 85% da altura da tela e utiliza CSS Grid para dividir o espaço em duas colunas de proporções iguais, contendo a apresentação profissional e o terminal decorativo.

A seção de projetos utiliza um carrossel horizontal, desenvolvido com Flexbox, CSS Scroll Snap e JavaScript, permitindo visualizar um projeto por vez e navegar utilizando botões, indicadores ou teclado.

A seção de tecnologias possui cinco colunas na versão desktop, enquanto os interesses pessoais são organizados inicialmente em três colunas.

Os ícones das tecnologias são disponibilizados pela biblioteca Devicon. Os demais ícones utilizam Bootstrap Icons. Os ícones das tecnologias possuem uma cor neutra inicialmente e passam a apresentar a cor característica de cada marca quando o usuário posiciona o mouse sobre o card.

A responsividade foi desenvolvida utilizando media queries com dois pontos de adaptação:

- **900px:** reorganização do menu, da apresentação inicial, das informações dos projetos e redução da grade de tecnologias para três colunas;
- **600px:** redução de fontes e espaçamentos, organização das tecnologias e interesses em duas colunas e apresentação do texto da seção Sobre Mim em uma única coluna.

## 4. Mapeamento dos recursos técnicos obrigatórios de CSS

Os principais recursos exigidos na disciplina estão identificados no arquivo `css/style.css` por comentários com a indicação `REQ`, seguida do número correspondente.

| Nº | Recurso | Aplicação no projeto |
|---|---|---|
| 1 | **Seletores CSS** | Seletores de elemento (`body`), classe (`.card`), ID (`#sobre`), agrupamento (`h1, h2, h3`), combinador de filho direto (`.nav > .nav__inner`), pseudoclasses (`:hover` e `:nth-child`) e pseudoelemento (`body::before`). |
| 2 | **Cores** | Utilização de HEX, `rgb()` e `rgba()` nas variáveis do `:root`. A palavra-chave `currentColor` é aplicada nos botões, no indicador de disponibilidade e no cursor do terminal. |
| 3 | **Gradientes** | Utilização de `linear-gradient()` no fundo do `body`, nos botões `.btn--primary` e `.card__link` e no título `.hero__title`. Gradientes radiais também são utilizados no planeta e nas estrelas. |
| 4 | **CSS Columns** | A classe `.sobre__texto` utiliza `column-count: 2` e `column-gap: 20px`. Em telas de até 600px, o conteúdo passa para uma única coluna. |
| 5 | **Transformações 2D** | Utilização de `scale(1.05)` nos botões, `scale(1.03)` nas imagens dos projetos, `translateY(-5px)` nos cards e `translate(-50%, -50%) rotate(-27deg)` nos anéis do planeta. |
| 6 | **Transition** | Transições de 0,3 segundo nos links, botões e cards de tecnologias e interesses. As imagens dos projetos utilizam transição de 0,4 segundo. |
| 7 | **Animation** | Utilização de `@keyframes piscar` no indicador de disponibilidade e no cursor do terminal, além de `@keyframes flutuar` no planeta e no terminal decorativo. |
| 8 | **Border Image** | Aplicação na classe `.card--destaque`, utilizando `border-image: linear-gradient(90deg, #059669, #6ee7b7) 1`, destacando o terceiro projeto. |
| 9 | **Múltiplos backgrounds** | Utilização de dois gradientes radiais sobrepostos na classe `.hero`, criando efeitos de iluminação. O fundo estrelado também utiliza três camadas de gradientes radiais. |
| 10 | **Fontes personalizadas** | Dois blocos `@font-face` carregam localmente as fontes Space Grotesk Bold e Inter Regular, aplicadas respectivamente aos títulos e aos textos. |
| 11 | **Paged Media** | Utilização de `@page` com tamanho A4 e margem de 15mm, além de `@media print` para adaptar o conteúdo à impressão. O botão de impressão utiliza `window.print()`. |

## 5. Projetos apresentados

### 5.1 Nortrek

Aplicação web desenvolvida em PHP para gerenciar o catálogo e o estoque de uma loja de equipamentos de camping e trilhas. Possui vitrine de produtos, carrinho de compras, gerenciamento de produtos e diferentes perfis de acesso.

**Tecnologias:** HTML5, CSS3, PHP e PostgreSQL.

**Repositório:**  
https://github.com/GabrielFachinello09/nortrek

### 5.2 Consultoria de Empresa

Projeto de análise exploratória de dados desenvolvido em Python, utilizando bibliotecas para manipulação e visualização de dados, com foco em consultoria empresarial.

**Tecnologias:** Python, Pandas e Seaborn.

**Repositório:**  
https://github.com/GabrielFachinello09/analise-dados/

### 5.3 API no MongoDB

API desenvolvida para gerenciamento de produtos de uma loja, permitindo operações de criação, consulta, atualização e exclusão de registros armazenados em um banco de dados MongoDB.

**Tecnologias:** JavaScript e MongoDB.

**Repositório:**  
https://github.com/GabrielFachinello09/api_mongodb

## 6. Recursos complementares

Além dos recursos obrigatórios, foram utilizados outros elementos para melhorar a experiência de navegação:

- CSS Grid e Flexbox para organização do layout;
- `backdrop-filter` para criação do efeito de vidro;
- Variáveis CSS para organização das cores;
- CSS Scroll Snap para alinhamento dos projetos no carrossel;
- JavaScript para navegação entre os projetos;
- Suporte à reprodução de vídeo para demonstração de projetos;
- Bibliotecas Devicon e Bootstrap Icons;
- Atributos de acessibilidade, como `aria-label` e `aria-hidden`;
- Media query `prefers-reduced-motion` para reduzir animações CSS conforme as preferências do usuário;
- Navegação interna por meio dos identificadores das seções.

## 7. Links e contato

O portfólio disponibiliza links para meu perfil no GitHub, para os repositórios dos projetos apresentados e para contato por e-mail.

**GitHub:**  
https://github.com/GabrielFachinello09

**E-mail:**  
gabriel.fachinello012@gmail.com

O site também possui um botão que permite abrir a janela de impressão do navegador e salvar uma versão do portfólio em PDF, com fundo claro, sem elementos decorativos e com os projetos apresentados de forma sequencial.

## 8. Considerações finais

O desenvolvimento deste portfólio possibilitou aplicar na prática os conhecimentos adquiridos durante a unidade curricular de Linguagem de Marcação, principalmente em HTML5, CSS3, organização de código, estilização e responsividade.

Durante a elaboração do projeto, também foram utilizados recursos complementares de JavaScript para tornar a navegação mais interativa. A escolha de apresentar projetos reais permitiu reunir diferentes conhecimentos desenvolvidos ao longo do curso, incluindo programação web, bancos de dados e análise de dados.

Como próximos passos, pretendo continuar aprimorando meus conhecimentos em desenvolvimento de sistemas, elaborar novos projetos e atualizar o portfólio conforme minha evolução profissional.