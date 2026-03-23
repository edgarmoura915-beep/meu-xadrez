<!DOCTYPE html>
<html>
<head>
    <title>Meu Xadrez do Termux</title>
    <link rel="stylesheet" href="https://unpkg.com/@chrisoakman/chessboardjs@1.0.0/dist/chessboard-1.0.0.min.css">
</head>
<body style="background: #222; color: white; text-align: center; font-family: sans-serif;">
    <h1>♟️ Meu Jogo de Xadrez (Via Termux)</h1>
    <div id="myBoard" style="width: 400px; margin: auto;"></div>
    <br>
    <button onclick="board.start()">Reiniciar Tabuleiro</button>
    
    <script src="https://code.jquery.com/jquery-3.5.1.min.js"></script>
    <script src="https://unpkg.com/@chrisoakman/chessboardjs@1.0.0/dist/chessboard-1.0.0.min.js"></script>
    <script>
        var board = Chessboard('myBoard', 'start');
    </script>
</body>
</html>
