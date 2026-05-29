# Frontend Mentor - Product preview card component solution

Esta é a minha solução para o desafio do [Product preview card component no Frontend Mentor](https://www.frontendmentor.io/challenges/product-preview-card-component-GO7UmttRfa). Os desafios do Frontend Mentor me ajudam a melhorar minhas habilidades de codificação construindo projetos realistas.

## Sumário

- [Visão Geral](#visão-geral)
  - [O desafio](#o-desafio)
  - [Screenshot](#screenshot)
- [Meu processo](#meu-processo)
  - [Construído com](#construído-com)
  - [O que eu aprendi](#o-que-eu-aprendi)
  - [Evolução Pessoal](#evolução-pessoal)

## Visão Geral

### O desafio

Os usuários devem ser capazes de:

- Visualizar o layout ideal para o componente, dependendo do tamanho da tela do dispositivo (Desktop finalizado).
- Ver os estados de *hover* e foco para elementos interativos.

### Screenshot

![Minha Solução](images\minha-solucao.png)

## Meu Processo

### Construído com

- Marcação HTML5 semântica
- Propriedades personalizadas de CSS (Variáveis)
- CSS Grid (Layout de duas colunas)
- Flexbox (Para alinhamento global e estrutura do botão)

### O que eu aprendi

Este projeto foi um verdadeiro exercício de resiliência. Após esbarrar em erros de layout e ver a página se desfazer a cada tentativa desesperada, a maior virada de chave foi **acalmar, resetar o código, começar do zero e reconstruir**. 

Usando o `F12` (Developer Tools) do navegador para inspecionar cada elemento de forma minuciosa, encontrei o caminho. Percebi que as divs tinham espaço para se mover dentro do grid, então apliquei o `justify-self (start/end)` para fazê-las se abraçarem perfeitamente no centro. Essa foi uma lição valiosa que puxei como bagagem dos exercícios anteriores.

A maior "pedra no sapato" foi domar o comportamento do CSS Grid e entender o isolamento dos blocos. Demorei um pouco para compreender que o grid era uma estrutura à parte e como eu deveria relacionar o `body` com o `footer` para alcançar o alinhamento centralizado que eu tinha planejado.

**Em termos técnicos, meu grande aprendizado de hoje foi:**
> A responsividade e o layout também são exercícios de resiliência. O encaixe perfeito só acontece se você respeitar as proporções da página. As divs vão se distribuir em quantos espaços você quiser, mas é preciso entender que espaço de mais ou espaço de menos vai atrapalhar o fluxo do layout.

## Evolução Pessoal

Se alguém me dissesse no início da semana que eu estaria resolvendo grids na raça, eu não acreditaria. Para quem afirmava com toda a certeza do mundo que o meu lugar era estritamente no **Back-end** e que faria apenas o mínimo necessário de Front-end, este segundo projeto (feito na marra logo na minha primeira semana estudando CSS) quebrou preconceitos. Esses exercícios têm me dado uma visão muito positiva e criando uma chance real de interesse pelo desenvolvimento de interfaces.