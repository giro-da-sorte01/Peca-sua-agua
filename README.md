<!DOCTYPE html>
<html>
<head>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Entrega do Garrafão de Água</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f0f8ff;
            margin: 0;
            padding: 10px;
            overflow: hidden;
        }
        #game-container {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
        }
        #labirinto {
            width: 300px;
            height: 300px;
            position: relative;
            background-color: #e6f7ff;
            border: 3px solid #0066cc;
            margin: 0 auto;
            overflow: hidden;
        }
        #garrafao {
            width: 25px;
            height: 40px;
            background-color: #0066cc;
            border-radius: 5px;
            position: absolute;
            top: 20px;
            left: 20px;
            z-index: 10;
            transition: all 0.2s;
        }
        #destino {
            width: 30px;
            height: 30px;
            background-color: #228B22;
            border-radius: 50%;
            position: absolute;
            bottom: 20px;
            right: 20px;
            z-index: 5;
        }
        .parede {
            background-color: #333;
            position: absolute;
            z-index: 2;
        }
        #instrucoes {
            margin: 15px 0;
            font-weight: bold;
            color: #0066cc;
        }
        #logo {
            max-width: 150px;
            margin-bottom: 10px;
        }
    </style>
</head>
<body>
    <div id="game-container">
        <img id="logo" src="https://via.placeholder.com/150x50?text=ÁGUA+PURA" alt="Logo Água Pura">
        <h2>Leve o Garrafão até a Casa!</h2>
        <p id="instrucoes">Use as setas ou arraste o garrafão pelo caminho correto</p>
        
        <div id="labirinto">
            <!-- Garrafão -->
            <div id="garrafao"></div>
            
            <!-- Destino (casa do cliente) -->
            <div id="destino"></div>
            
            <!-- Paredes do labirinto (criei um caminho complexo) -->
            <div class="parede" style="width: 250px; height: 20px; top: 50px; left: 20px;"></div>
            <div class="parede" style="width: 20px; height: 100px; top: 50px; left: 250px;"></div>
            <div class="parede" style="width: 150px; height: 20px; top: 150px; left: 20px;"></div>
            <div class="parede" style="width: 20px; height: 100px; top: 70px; left: 150px;"></div>
            <div class="parede" style="width: 80px; height: 20px; top: 200px; left: 150px;"></div>
            <div class="parede" style="width: 20px; height: 80px; top: 120px; left: 80px;"></div>
        </div>
    </div>

    <script>
        const garrafao = document.getElementById('garrafao');
        const destino = document.getElementById('destino');
        const labirinto = document.getElementById('labirinto');
        let posX = 20, posY = 20;
        let isDragging = false;

        // Controles para desktop (teclado)
        document.addEventListener('keydown', (e) => {
            const step = 10;
            const labWidth = labirinto.offsetWidth - garrafao.offsetWidth;
            const labHeight = labirinto.offsetHeight - garrafao.offsetHeight;
            
            switch(e.key) {
                case 'ArrowUp': posY = Math.max(0, posY - step); break;
                case 'ArrowDown': posY = Math.min(labHeight, posY + step); break;
                case 'ArrowLeft': posX = Math.max(0, posX - step); break;
                case 'ArrowRight': posX = Math.min(labWidth, posX + step); break;
            }

            garrafao.style.top = posY + 'px';
            garrafao.style.left = posX + 'px';
            checkWin();
        });

        // Controles para mobile (arrastar)
        garrafao.addEventListener('touchstart', () => isDragging = true);
        document.addEventListener('touchend', () => isDragging = false);
        
        document.addEventListener('touchmove', (e) => {
            if (!isDragging) return;
            e.preventDefault();
            
            const touch = e.touches[0];
            const rect = labirinto.getBoundingClientRect();
            
            posX = touch.clientX - rect.left - garrafao.offsetWidth/2;
            posY = touch.clientY - rect.top - garrafao.offsetHeight/2;
            
            // Limita ao labirinto
            posX = Math.max(0, Math.min(posX, rect.width - garrafao.offsetWidth));
            posY = Math.max(0, Math.min(posY, rect.height - garrafao.offsetHeight));
            
            garrafao.style.left = posX + 'px';
            garrafao.style.top = posY + 'px';
            checkWin();
        });

        // Verifica colisão com o destino
        function checkWin() {
            const garrafaoRect = garrafao.getBoundingClientRect();
            const destinoRect = destino.getBoundingClientRect();
            
            if (
                garrafaoRect.right > destinoRect.left &&
                garrafaoRect.left < destinoRect.right &&
                garrafaoRect.bottom > destinoRect.top &&
                garrafaoRect.top < destinoRect.bottom
            ) {
                setTimeout(() => {
                    alert('Parabéns! Você conseguiu entregar a água! 🎉');
                    window.location.href = 'https://wa.me/5591984401268?text=GOSTARIA%20DE%20UMA%20ÁGUA%20AQUI%20EM%20CASA';
                }, 300);
            }
        }

        // Detecta se é mobile para alterar as instruções
        if (/Mobi|Android/i.test(navigator.userAgent)) {
            document.getElementById('instrucoes').textContent = "Arraste o garrafão pelo caminho correto";
        }
    </script>
</body>
</html>
