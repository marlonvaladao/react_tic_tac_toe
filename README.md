# React Tic Tac Toe

Este repositório contém a implementação do jogo da velha (Tic-Tac-Toe) utilizando React, desenvolvida como atividade prática da disciplina.

## Descrição do projeto

O objetivo do projeto é reconstruir o jogo da velha aplicando conceitos fundamentais do React, tais como:

- Componentização (Square, Board, Game)
- Comunicação via props
- Gerenciamento de estado com useState
- Imutabilidade no tratamento de estados
- Lifting state up (estado controlado por componente pai)
- Renderização condicional
- Mapeamento de listas para exibição do histórico de jogadas

A aplicação permite:

- Alternar as jogadas entre X e O
- Exibir o próximo jogador ou o vencedor
- Navegar entre jogadas anteriores utilizando o histórico de movimentos

## Tecnologias utilizadas

- Node.js  
- Create React App  
- React  
- JavaScript (ES6)  
- CSS  

## Estrutura dos arquivos principais

Dentro da pasta `src/` encontram-se os arquivos:

- `Square.js` – Representa cada posição do tabuleiro  
- `Board.js` – Controla o tabuleiro 3x3 e as jogadas  
- `Game.js` – Gerencia o histórico de jogadas e navegação entre estados anteriores  
- `calculateWinner.js` – Função auxiliar que determina o vencedor  
- `App.js` – Componente raiz da aplicação  
- `index.js` – Arquivo responsável pela renderização da aplicação  
- `styles.css` – Estilos aplicados ao jogo  

## Como executar o projeto

1. Clonar o repositório:

```bash
git clone https://github.com/marlonvaladao/react_tic_tac_toe.git

2. Acessar a pasta do projeto:
cd react_tic_tac_toe


3. Instalar as dependências:
npm install


4. Iniciar o ambiente de desenvolvimento:
npm start


A aplicação será iniciada em http://localhost:3000/.

## Licença
Este projeto está licenciado sob uma licença Creative Commons.
Consulte o arquivo LICENSE para mais informações.
