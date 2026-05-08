<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Córdoba Capital RP | Oficial</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --cba-rojo: #C83338;
            --cba-blanco: #FFFFFF;
            --cba-azul: #006699;
            --accent: #ffca28;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: #000;
            color: white;
            margin: 0;
            overflow-x: hidden;
            width: 100%;
        }

        .hero-bg {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.75)), url('bandera.jpg');
            background-size: cover;
            background-position: center;
            z-index: -1;
        }

        header {
            height: 70vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            width: 100%;
            padding: 0;
        }

        /* --- AQUÍ EL ARREGLO DE CORDOBA --- */
        .titulo-cba {
            font-size: 20vw; /* Tamaño basado puramente en el ancho de pantalla */
            font-weight: 1000;
            margin: 0;
            line-height: 0.8;
            width: 100%;
            display: block;
            background: linear-gradient(to right, var(--cba-rojo) 33%, var(--cba-blanco) 33%, var(--cba-blanco) 66%, var(--cba-azul) 66%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 30px rgba(0,0,0,0.9));
            text-transform: uppercase;
            white-space: nowrap; /* Evita que se baje de línea */
        }

        .sub-titulo {
            font-size: 5vw;
            letter-spacing: 2vw;
            font-weight: 300;
            margin: 0;
            color: var(--cba-blanco);
            text-shadow: 2px 2px 20px rgba(0,0,0,0.8);
        }

        /* STICKERS */
        .sticker-v {
            position: fixed;
            z-index: 1000;
            display: flex;
            flex-direction: column;
            align-items: center;
            animation: float 5s ease-in-out infinite;
        }
        .fernet-v { bottom: 40px; left: 40px; color: #3d1b10; transform: rotate(-15deg); }
        .coca-v { top: 40px; right: 40px; color: #e41e26; transform: rotate(15deg); }
        
        .sticker-label {
            font-size: 0.9rem; background: white; color: black; padding: 4px 12px;
            border-radius: 5px; margin-top: -10px; border: 2px solid black; font-weight: 900;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0) rotate(-10deg); }
            50% { transform: translateY(-20px) rotate(10deg); }
        }

        .card-valen {
            background: rgba(0, 0, 0, 0.9); border: 4px solid var(--accent);
            border-radius: 30px; padding: 40px; max-width: 500px;
            margin: -100px auto 50px; text-align: center; backdrop-filter: blur(15px);
            box-shadow: 0 10px 40px rgba(0,0,0,0.8);
        }

        .facciones-grid {
            display: grid; grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 25px; padding: 0 5% 100px;
        }

        .f-card {
            background: rgba(255,255,255,0.07); border-radius: 25px; height: 240px;
            position: relative; overflow: hidden; border: 1px solid rgba(255,255,255,0.15);
            transition: 0.4s ease;
        }

        .f-card:hover { transform: translateY(-12px); background: rgba(255,255,255,0.1); }

        .f-info { height: 100%; display: flex; flex-direction: column; justify-content: center; align-items: center; }
        .f-info h3 { font-size: 2rem; margin-top: 15px; text-align: center; }
        .f-info i { font-size: 4rem; }

        .f-jefe {
            position: absolute; bottom: -100%; width: 100%; height: 100%;
            display: flex; flex-direction: column; justify-content: center; align-items: center;
            transition: 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); background: var(--cba-azul);
        }
        .f-jefe h3 { font-size: 2.5rem; font-weight: 900; }

        .f-card:hover .f-jefe { bottom: 0; }

        #music-btn {
            position: fixed; bottom: 30px; right: 30px;
            background: var(--accent); color: #000; padding: 20px 35px;
            border-radius: 60px; font-size: 1.2rem; font-weight: 900;
            cursor: pointer; z-index: 9999; border: none;
            display: flex; align-items: center; gap: 15px;
            box-shadow: 0 0 30px rgba(255,202,40,0.6);
        }

        .discord-btn {
            background: #5865F2; color: white; padding: 20px 50px;
            border-radius: 15px; text-decoration: none; font-weight: 900;
            font-size: 1.5rem; display: inline-block; margin-bottom: 80px;
        }

        @media (max-width: 768px) {
            .titulo-cba { font-size: 22vw; }
            .sub-titulo { font-size: 6vw; letter-spacing: 3vw; }
        }
    </style>
</head>
<body>

<div class="hero-bg"></div>

<button id="music-btn" onclick="controlarMusica()">
    <i id="icon-m" class="fas fa-play"></i> 
    <span id="text-m">DALE PLAY AL CUARTETO</span>
</button>

<div class="sticker-v fernet-v">
    <i class="fas fa-wine-bottle fa-5x"></i>
    <div class="sticker-label">FERNET</div>
</div>
<div class="sticker-v coca-v">
    <i class="fas fa-glass-whiskey fa-5x"></i>
    <div class="sticker-label">COCA COLA</div>
</div>

<header>
    <h1 class="titulo-cba">CÓRDOBA</h1>
    <h2 class="sub-titulo">CAPITAL RP</h2>
</header>

<div class="card-valen">
    <i class="fas fa-crown" style="color: var(--accent); font-size: 4rem;"></i>
    <h2 style="text-transform: uppercase; font-size: 3rem;">VALEN</h2>
    <p style="color: var(--accent); font-weight: bold; font-size: 1.5rem;">FUNDADOR</p>
    <p style="color: #2ecc71; font-weight: 800; margin-top: 15px; font-size: 1.1rem;">
        <i class="fas fa-circle"></i> FUNDADOR ACTIVO
    </p>
</div>

<div style="text-align: center;">
    <a href="#" class="discord-btn"><i class="fab fa-discord"></i> ENTRAR AL DISCORD</a>
</div>

<div class="facciones-grid">
    <div class="f-card" style="border-bottom: 7px solid #0056b3;">
        <div class="f-info"><i class="fas fa-shield-halved"></i><h3>Policía de Córdoba</h3></div>
        <div class="f-jefe" style="background: #0056b3;"><p>JEFE DE FACCIÓN</p><h3>VALEN</h3></div>
    </div>
    <div class="f-card" style="border-bottom: 7px solid #002244;">
        <div class="f-info"><i class="fas fa-building-shield"></i><h3>Policía Federal</h3></div>
        <div class="f-jefe" style="background: #002244;"><p>JEFE DE FACCIÓN</p><h3>LAUTARO</h3></div>
    </div>
    <div class="f-card" style="border-bottom: 7px solid #ff6600;">
        <div class="f-info"><i class="fas fa-anchor"></i><h3>Prefectura</h3></div>
        <div class="f-jefe" style="background: #ff6600;"><p>JEFE DE FACCIÓN</p><h3>BENJAMÍN</h3></div>
    </div>
    <div class="f-card" style="border-bottom: 7px solid #d32f2f;">
        <div class="f-info"><i class="fas fa-fire"></i><h3>Bomberos</h3></div>
        <div class="f-jefe" style="background: #d32f2f;"><p>JEFE DE FACCIÓN</p><h3>VALEN</h3></div>
    </div>
    <div class="f-card" style="border-bottom: 7px solid #28a745;">
        <div class="f-info"><i class="fas fa-ambulance"></i><h3>107 Cordobés</h3></div>
        <div class="f-jefe" style="background: #28a745;"><p>JEFE DE FACCIÓN</p><h3>ISA</h3></div>
    </div>
    <div class="f-card" style="border-bottom: 7px solid #f1c40f;">
        <div class="f-info"><i class="fas fa-car-side" style="color: #f1c40f;"></i><h3>Seguridad Vial</h3></div>
        <div class="f-jefe" style="background: #f1c40f; color: black;"><p>JEFE DE FACCIÓN</p><h3>ALAN</h3></div>
    </div>
    <div class="f-card" style="border-bottom: 7px solid #7f8c8d;">
        <div class="f-info"><i class="fas fa-user-shield"></i><h3>Guardia Local</h3></div>
        <div class="f-jefe" style="background: #7f8c8d;"><p>JEFE DE FACCIÓN</p><h3>IAN</h3></div>
    </div>
</div>

<audio id="musica" loop>
    <source src="musica.mp3" type="audio/mpeg">
    <source src="https://sc.mvy.com.ar:9964/stream" type="audio/mpeg">
</audio>

<script>
    const player = document.getElementById("musica");
    const btnText = document.getElementById("text-m");
    const btnIcon = document.getElementById("icon-m");
    player.volume = 0.25;

    function controlarMusica() {
        if (player.paused) {
            player.play().then(() => {
                btnText.innerText = "PAUSAR";
                btnIcon.classList.replace("fa-play", "fa-pause");
            }).catch(e => {
                alert("¡Hacé clic en cualquier lado primero para activar el audio!");
            });
        } else {
            player.pause();
            btnText.innerText = "DALE PLAY AL CUARTETO";
            btnIcon.classList.replace("fa-pause", "fa-play");
        }
    }
</script>

</body>
</html>
