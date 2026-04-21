<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Tic Tac Toe - Ultimate Edition</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Arial', sans-serif;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: white;
    }

    .game-container {
      text-align: center;
      background: rgba(255, 255, 255, 0.1);
      padding: 30px;
      border-radius: 20px;
      backdrop-filter: blur(10px);
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.3);
    }

    h1 {
      font-size: 3em;
      margin-bottom: 20px;
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
    }

    .status {
      font-size: 1.5em;
      margin-bottom: 30px;
      font-weight: bold;
    }

    .board {
      display: grid;
      grid-template-columns: repeat(3, 120px);
      grid-template-rows: repeat(3, 120px);
      gap: 10px;
      margin: 30px auto;
      perspective: 1000px;
    }

    .cell {
      background: rgba(255, 255, 255, 0.9);
      border: none;
      border-radius: 15px;
      font-size: 4em;
      font-weight: bold;
      color: #333;
      cursor: pointer;
      transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
      position: relative;
      overflow: hidden;
    }

    .cell:hover {
      transform: translateY(-5px) scale(1.05);
      box-shadow: 0 15px 30px rgba(0, 0, 0, 0.4);
    }

    .cell:active {
      transform: translateY(-2px) scale(1.02);
    }

    .cell.x {
      color: #e74c3c;
      background: linear-gradient(135deg, #ff6b6b, #ee5a52);
    }

    .cell.o {
      color: #3498db;
      background: linear-gradient(135deg, #74b9ff, #0984e3);
    }

    .cell.winning {
      animation: winPulse 0.6s infinite alternate;
      background: linear-gradient(45deg, #f39c12, #e67e22) !important;
      color: white !important;
    }

    @keyframes winPulse {
      0% {
        transform: scale(1) rotate(0deg);
      }

      100% {
        transform: scale(1.1) rotate(5deg);
      }
    }

    .controls {
      margin-top: 30px;
    }

    button {
      background: linear-gradient(45deg, #f39c12, #e67e22);
      color: white;
      border: none;
      padding: 15px 30px;
      font-size: 1.2em;
      border-radius: 50px;
      cursor: pointer;
      margin: 0 10px;
      transition: all 0.3s ease;
      box-shadow: 0 5px 15px rgba(0, 0, 0, 0.2);
    }

    button:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
    }

    button:active {
      transform: translateY(-1px);
    }

    .score {
      display: flex;
      justify-content: space-around;
      width: 400px;
      margin: 20px auto;
      font-size: 1.3em;
    }

    .score div {
      padding: 10px 20px;
      background: rgba(255, 255, 255, 0.2);
      border-radius: 10px;
    }

    .celebration {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 1000;
    }

    .confetti {
      position: absolute;
      width: 10px;
      height: 10px;
      background: #f1c40f;
      animation: confetti-fall 3s linear infinite;
    }

    @keyframes confetti-fall {
      0% {
        transform: translateY(-100vh) rotate(0deg);
        opacity: 1;
      }

      100% {
        transform: translateY(100vh) rotate(720deg);
        opacity: 0;
      }
    }

    @media (max-width: 600px) {
      .board {
        grid-template-columns: repeat(3, 90px);
        grid-template-rows: repeat(3, 90px);
      }

      h1 {
        font-size: 2em;
      }

      .cell {
        font-size: 2.5em;
      }
    }
  </style>
</head>

<body>
  <div class="celebration" id="celebration"></div>

  <div class="game-container">
    <h1>🎮 Tic Tac Toe</h1>
    <div class="score">
      <div>X: <span id="scoreX">0</span></div>
      <div>O: <span id="scoreO">0</span></div>
      <div>Ties: <span id="scoreTie">0</span></div>
    </div>
    <div class="status" id="status">Player X's turn</div>
    <div class="board" id="board"></div>
    <div class="controls">
      <button onclick="resetGame()">New Game</button>
      <button onclick="resetScore()">Reset Score</button>
    </div>
  </div>

  <script>
    class TicTacToe {
      constructor() {
        this.board = ['', '', '', '', '', '', '', '', ''];
        this.currentPlayer = 'X';
        this.gameActive = true;
        this.score = {
          X: 0,
          O: 0,
          tie: 0
        };
        this.initBoard();
        this.updateStatus();
        this.updateScore();
      }
      initBoard() {
        const board = document.getElementById('board');
        board.innerHTML = '';
        for (let i = 0; i < 9; i++) {
          const cell = document.createElement('button');
          cell.classList.add('cell');
          cell.dataset.index = i;
          cell.addEventListener('click', () => this.makeMove(i));
          board.appendChild(cell);
        }
      }
      makeMove(index) {
        if (this.board[index] !== '' || !this.gameActive) return;
        this.board[index] = this.currentPlayer;
        document.querySelector(`[data-index="${index}"]`).textContent = this.currentPlayer;
        document.querySelector(`[data-index="${index}"]`).classList.add(this.currentPlayer.toLowerCase());
        if (this.checkWinner()) {
          this.endGame(`Player ${this.currentPlayer} WINS! 🎉`);
          this.celebrate();
          this.score[this.currentPlayer]++;
        } else if (this.board.every(cell => cell !== '')) {
          this.endGame("It's a TIE! 🤝");
          this.score.tie++;
        } else {
          this.currentPlayer = this.currentPlayer === 'X' ? 'O' : 'X';
          this.updateStatus();
        }
        this.updateScore();
      }
      checkWinner() {
        const winPatterns = [
          [0, 1, 2],
          [3, 4, 5],
          [6, 7, 8], // rows
          [0, 3, 6],
          [1, 4, 7],
          [2, 5, 8], // columns
          [0, 4, 8],
          [2, 4, 6] // diagonals
        ];
        for (let pattern of winPatterns) {
          const [a, b, c] = pattern;
          if (this.board[a] && this.board[a] === this.board[b] && this.board[a] === this.board[c]) {
            this.highlightWin(pattern);
            return true;
          }
        }
        return false;
      }
      highlightWin(pattern) {
        pattern.forEach(index => {
          document.querySelector(`[data-index="${index}"]`).classList.add('winning');
        });
      }
      endGame(message) {
        this.gameActive = false;
        document.getElementById('status').textContent = message;
      }
      updateStatus() {
        document.getElementById('status').textContent = `Player ${this.currentPlayer}'s turn`;
      }
      updateScore() {
        document.getElementById('scoreX').textContent = this.score.X;
        document.getElementById('scoreO').textContent = this.score.O;
        document.getElementById('scoreTie').textContent = this.score.tie;
      }
      celebrate() {
        const celebration = document.getElementById('celebration');
        celebration.innerHTML = '';
        for (let i = 0; i < 100; i++) {
          const confetti = document.createElement('div');
          confetti.classList.add('confetti');
          confetti.style.left = Math.random() * 100 + '%';
          confetti.style.backgroundColor = ['#f1c40f', '#e74c3c', '#3498db', '#2ecc71'][Math.floor(Math.random() * 4)];
          confetti.style.animationDelay = Math.random() * 3 + 's';
          confetti.style.animationDuration = (Math.random() * 3 + 2) + 's';
          celebration.appendChild(confetti);
        }
        setTimeout(() => celebration.innerHTML = '', 5000);
      }
      reset() {
        this.board = ['', '', '', '', '', '', '', '', ''];
        this.currentPlayer = 'X';
        this.gameActive = true;
        document.querySelectorAll('.cell').forEach(cell => {
          cell.textContent = '';
          cell.className = 'cell';
        });
        document.getElementById('celebration').innerHTML = '';
        this.updateStatus();
      }
    }
    let game = new TicTacToe();

    function resetGame() {
      game.reset();
    }

    function resetScore() {
      game.score = {
        X: 0,
        O: 0,
        tie: 0
      };
      game.updateScore();
    }
  </script>
</body>

</html>
