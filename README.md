# Projeto:web_ticket.zip

Este repositório contém o código do projeto solicitado, baseado no PDF fornecido.

## Conteúdo
- Jogo da Velha em React (index.html)
- TODO.md
- LICENSE (Creative Commons)

## Como executar
Abra o arquivo index.html no navegador.

<!DOCTYPE html>
<html lang="pt-BR">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>React - Jogo da Velha</title>

    <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>

    <style>
      .board-row {
        display: flex;
      }
      .square {
        width: 60px;
        height: 60px;
        background: #fff;
        border: 1px solid #999;
        font-size: 24px;
        font-weight: bold;
        text-align: center;
        line-height: 60px;
        cursor: pointer;
      }
      .status {
        margin-bottom: 10px;
        font-weight: bold;
      }
    </style>
  </head>
  <body>
    <div id="root"></div>

    <script type="text/babel">
      function Square({ value, onSquareClick }) {
        return (
          <button className="square" onClick={onSquareClick}>
            {value}
          </button>
        );
      }

      function Board({ xIsNext, squares, onPlay }) {
        function handleClick(i) {
          if (squares[i] || calculateWinner(squares)) return;

          const nextSquares = squares.slice();
          nextSquares[i] = xIsNext ? "X" : "O";
          onPlay(nextSquares);
        }

        const winner = calculateWinner(squares);
        let status;
        if (winner) {
          status = "Vencedor: " + winner;
        } else {
          status = "Próximo jogador: " + (xIsNext ? "X" : "O");
        }

        return (
          <>
            <div className="status">{status}</div>
            <div className="board-row">
              <Square value={squares[0]} onSquareClick={() => handleClick(0)} />
              <Square value={squares[1]} onSquareClick={() => handleClick(1)} />
              <Square value={squares[2]} onSquareClick={() => handleClick(2)} />
            </div>
            <div className="board-row">
              <Square value={squares[3]} onSquareClick={() => handleClick(3)} />
              <Square value={squares[4]} onSquareClick={() => handleClick(4)} />
              <Square value={squares[5]} onSquareClick={() => handleClick(5)} />
            </div>
            <div className="board-row">
              <Square value={squares[6]} onSquareClick={() => handleClick(6)} />
              <Square value={squares[7]} onSquareClick={() => handleClick(7)} />
              <Square value={squares[8]} onSquareClick={() => handleClick(8)} />
            </div>
          </>
        );
      }

      function Game() {
        const [history, setHistory] = React.useState([Array(9).fill(null)]);
        const [currentMove, setCurrentMove] = React.useState(0);
        const xIsNext = currentMove % 2 === 0;
        const currentSquares = history[currentMove];

        function handlePlay(nextSquares) {
          const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
          setHistory(nextHistory);
          setCurrentMove(nextHistory.length - 1);
        }

        function jumpTo(move) {
          setCurrentMove(move);
        }

        const moves = history.map((squares, move) => {
          let description;
          if (move > 0) {
            description = "Ir para jogada #" + move;
          } else {
            description = "Ir para o início do jogo";
          }
          return (
            <li key={move}>
              <button onClick={() => jumpTo(move)}>{description}</button>
            </li>
          );
        });

        return (
          <div className="game">
            <div className="game-board">
              <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
            </div>
            <div className="game-info">
              <ol>{moves}</ol>
            </div>
          </div>
        );
      }

      function calculateWinner(squares) {
        const lines = [
          [0, 1, 2],
          [3, 4, 5],
          [6, 7, 8],
          [0, 3, 6],
          [1, 4, 7],
          [2, 5, 8],
          [0, 4, 8],
          [2, 4, 6],
        ];
        for (let i = 0; i < lines.length; i++) {
          const [a, b, c] = lines[i];
          if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
            return squares[a];
          }
        }
        return null;
      }

      ReactDOM.render(<Game />, document.getElementById("root"));
    </script>
  </body>
</html>



<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Jogo da Velha - React</title>
  <style>
    
    .game {
      display: flex;
      gap: 20px;
      font-family: Arial, sans-serif;
      margin: 20px;
    }
    .game-board { }
    .status { margin-bottom: 10px; font-weight: bold; }
    .board-row { display: flex; }
    .square {

    
      width: 60px;
      height: 60px;
      margin: 4px;
      font-size: 24px;
      font-weight: bold;
      cursor: pointer;
    }
    .game-info ol { padding-left: 20px; }
  </style>
   <script src="https://unpkg.com/react@17/umd/react.development.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js" crossorigin></script>
  <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
</head>
<body>
  <div id="root"></div>

  <script type="text/babel">
    function Square({ value, onClick }) {
      return (
        <button className="square" onClick={onClick}>
          {value}
        </button>
      );
    }

    function Board({ squares, onPlay, xIsNext }) {
      const nextValue = xIsNext ? "X" : "O";
      const winner = calculateWinner(squares);
      const status = winner
        ? Vencedor: ${winner}
        : Próximo jogador: ${nextValue};

      function handleClick(i) {
        if (squares[i] || winner) return;

        const nextSquares = squares.slice();
        nextSquares[i] = nextValue;
        onPlay(nextSquares);
      }

      return (
        <>
          <div className="status">{status}</div>

          <div className="board-row">
            {[0, 1, 2].map(i => (
              <Square key={i} value={squares[i]} onClick={() => handleClick(i)} />
            ))}
          </div>

          <div className="board-row">
            {[3, 4, 5].map(i => (
              <Square key={i} value={squares[i]} onClick={() => handleClick(i)} />
            ))}
          </div>

          <div className="board-row">
            {[6, 7, 8].map(i => (
              <Square key={i} value={squares[i]} onClick={() => handleClick(i)} />
            ))}
          </div>
        </>
      );
    }

    function Game() {
      const [history, setHistory] = React.useState([Array(9).fill(null)]);
      const [currentMove, setCurrentMove] = React.useState(0);

      const xIsNext = currentMove % 2 === 0;
      const currentSquares = history[currentMove];

      function handlePlay(nextSquares) {
        const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
        setHistory(nextHistory);
        setCurrentMove(nextHistory.length - 1);
      }

      function jumpTo(move) {
        setCurrentMove(move);
      }

      const moves = history.map((_, move) => {
        const description = move ? Ir para jogada #${move} : "Início do jogo";

        return (
          <li key={move}>
            <button onClick={() => jumpTo(move)}>{description}</button>
          </li>
        );
      });

      return (
        <div className="game">
          <div className="game-board">
            <Board 
              squares={currentSquares}
              onPlay={handlePlay}
              xIsNext={xIsNext}
            />
          </div>

          <div className="game-info">
            <ol>{moves}</ol>
          </div>
        </div>
      );
    }

    function calculateWinner(squares) {
      const lines = [
        [0,1,2],[3,4,5],[6,7,8],
        [0,3,6],[1,4,7],[2,5,8],
        [0,4,8],[2,4,6]
      ];
      for (let [a,b,c] of lines) {
        if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
          return squares[a];
        }
      }
      return null;
    }

    ReactDOM.render(<Game />, document.getElementById("root"));
  </script>
</body>
</html>
]


<!DOCTYPE html>
<html lang="pt-br">
<head>
   <meta charset="UTF-8" />
   <meta name="viewport" content="width=device-width, initial-scale=1.0" />
   <title>Meu Site React</title>
 
   <script src="https://unpkg.com/react@17/umd/react.development.js"></script>
   <script src="https://unpkg.com/react-dom@17/umd/react-dom.development.js"></script>
 
   <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
 
   <link
       rel="stylesheet"
       href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css"
   />
</head>
 
<body class="bg-light">
   <div id="root"></div>
 
   <script type="text/babel">
       function Navbar() {
           return (
               <nav className="navbar navbar-dark bg-dark">
                   <div className="container">
                       <span className="navbar-brand mb-0 h1">Meu Site React</span>
                   </div>
               </nav>
           );
       }
 
       function CardConteudo() {
           // Função para exibir o alerta personalizado
           const handleSaibaMais = () => {
               alert("Obrigado pelo seu interesse! Esta é uma demonstração de React com funcionalidades interativas.");
           };
 
           return (
               <div className="card mx-auto mt-5" style={{ width: "22rem" }}>
                   <img
                       src="https://placehold.co/300x200"
                       className="card-img-top"
                       alt="Imagem do Card"
                   />
 
                   <div className="card-body">
                       <h5 className="card-title">Título do Card</h5>
                       <p className="card-text">
                           Este é um card com imagem, texto descritivo e uma lista ordenada.
                       </p>
 
                       <ol>
                           <li>Primeiro item</li>
                           <li>Segundo item</li>
                           <li>Terceiro item</li>
                           <li>Quarto item</li>
                           <li>Quinto item</li>
                       </ol>
                       
                       {/* Botão Saiba Mais adicionado */}
                       <button 
                           className="btn btn-primary" 
                           onClick={handleSaibaMais}
                       >
                           Saiba mais
                       </button>
                   </div>
               </div>
           );
       }
 
       function Rodape() {
           return (
               <footer className="bg-dark text-white text-center p-3 fixed-bottom">
                   © 2025 - Meu Site React. Todos os direitos reservados.
               </footer>
           );
       }
 
       function App() {
           return (
               <div>
                   <Navbar />
                   <CardConteudo />
                   <Rodape />
               </div>
           );
       }
 
       ReactDOM.render(<App />, document.getElementById("root"));
   </script>
</body>
</html>
