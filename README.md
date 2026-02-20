<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Buscador de Libros con IA</title>
    <style>
        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 50px 20px;
            background-color: #050508;
            color: #e0e0e0;
            min-height: 100vh;
            overflow-x: hidden;
            position: relative;
        }
        /* Fondo del espacio con estrellitas animadas */
        body::before {
            content: "";
            position: absolute;
            top: -50%; left: -50%; width: 200%; height: 200%;
            background: transparent url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 400 400"><circle cx="20" cy="30" r="1" fill="white" opacity="0.8"/><circle cx="60" cy="80" r="1.5" fill="white" opacity="0.6"/><circle cx="90" cy="20" r="0.8" fill="white" opacity="0.9"/><circle cx="130" cy="110" r="2" fill="white" opacity="0.7"/><circle cx="170" cy="40" r="1.2" fill="white" opacity="0.5"/><circle cx="210" cy="90" r="1" fill="white" opacity="0.8"/><circle cx="250" cy="15" r="1.5" fill="white" opacity="0.6"/><circle cx="290" cy="130" r="0.9" fill="white" opacity="0.9"/><circle cx="330" cy="60" r="2.1" fill="white" opacity="0.7"/><circle cx="370" cy="100" r="1.1" fill="white" opacity="0.4"/><circle cx="30" cy="160" r="1.3" fill="white" opacity="0.8"/><circle cx="80" cy="210" r="0.7" fill="white" opacity="0.6"/><circle cx="110" cy="150" r="1.8" fill="white" opacity="0.9"/><circle cx="150" cy="230" r="1.4" fill="white" opacity="0.5"/><circle cx="190" cy="180" r="1" fill="white" opacity="0.8"/><circle cx="230" cy="240" r="2" fill="white" opacity="0.6"/><circle cx="270" cy="170" r="1.2" fill="white" opacity="0.9"/><circle cx="310" cy="220" r="0.8" fill="white" opacity="0.7"/><circle cx="350" cy="190" r="1.5" fill="white" opacity="0.5"/><circle cx="390" cy="250" r="1" fill="white" opacity="0.8"/><circle cx="15" cy="290" r="1.6" fill="white" opacity="0.6"/><circle cx="55" cy="340" r="0.9" fill="white" opacity="0.9"/><circle cx="100" cy="280" r="1.2" fill="white" opacity="0.7"/><circle cx="140" cy="360" r="2" fill="white" opacity="0.4"/><circle cx="180" cy="310" r="1" fill="white" opacity="0.8"/><circle cx="220" cy="350" r="1.4" fill="white" opacity="0.6"/><circle cx="260" cy="290" r="0.8" fill="white" opacity="0.9"/><circle cx="300" cy="370" r="1.8" fill="white" opacity="0.7"/><circle cx="340" cy="320" r="1.1" fill="white" opacity="0.5"/><circle cx="380" cy="380" r="1.3" fill="white" opacity="0.8"/><circle cx="45" cy="120" r="0.8" fill="white" opacity="0.7"/><circle cx="125" cy="70" r="1.1" fill="white" opacity="0.5"/><circle cx="205" cy="130" r="1.7" fill="white" opacity="0.8"/><circle cx="285" cy="80" r="0.9" fill="white" opacity="0.6"/><circle cx="365" cy="140" r="1.4" fill="white" opacity="0.9"/><circle cx="65" cy="260" r="1.2" fill="white" opacity="0.6"/><circle cx="135" cy="300" r="0.8" fill="white" opacity="0.9"/><circle cx="215" cy="270" r="1.5" fill="white" opacity="0.7"/><circle cx="295" cy="330" r="1" fill="white" opacity="0.5"/><circle cx="375" cy="280" r="1.9" fill="white" opacity="0.8"/><circle cx="50" cy="50" r="1.5" fill="white" opacity="0.8"/><circle cx="200" cy="150" r="1" fill="white" opacity="0.5"/><circle cx="350" cy="50" r="2" fill="white" opacity="0.9"/><circle cx="100" cy="300" r="1.5" fill="white" opacity="0.6"/><circle cx="250" cy="350" r="1" fill="white" opacity="0.4"/><circle cx="380" cy="250" r="2" fill="white" opacity="0.7"/><circle cx="20" cy="180" r="1.2" fill="white" opacity="0.7"/><circle cx="150" cy="20" r="1.8" fill="white" opacity="0.8"/><circle cx="300" cy="220" r="1" fill="white" opacity="0.5"/><circle cx="80" cy="380" r="2" fill="white" opacity="0.9"/><circle cx="380" cy="100" r="1.5" fill="white" opacity="0.6"/><circle cx="120" cy="120" r="1" fill="white" opacity="0.3"/><circle cx="280" cy="280" r="1.8" fill="white" opacity="0.8"/><circle cx="10" cy="310" r="1.2" fill="white" opacity="0.5"/><circle cx="220" cy="380" r="1.5" fill="white" opacity="0.7"/><circle cx="320" cy="360" r="1" fill="white" opacity="0.4"/><circle cx="180" cy="260" r="2.2" fill="white" opacity="0.9"/><circle cx="70" cy="210" r="1.3" fill="white" opacity="0.6"/><circle cx="75" cy="35" r="0.6" fill="white" opacity="0.8"/><circle cx="145" cy="95" r="1.4" fill="white" opacity="0.5"/><circle cx="225" cy="55" r="0.9" fill="white" opacity="0.9"/><circle cx="315" cy="25" r="1.7" fill="white" opacity="0.6"/><circle cx="355" cy="85" r="0.7" fill="white" opacity="0.8"/><circle cx="25" cy="115" r="1.5" fill="white" opacity="0.7"/><circle cx="95" cy="165" r="1" fill="white" opacity="0.4"/><circle cx="165" cy="125" r="1.8" fill="white" opacity="0.9"/><circle cx="245" cy="195" r="0.8" fill="white" opacity="0.5"/><circle cx="335" cy="145" r="1.6" fill="white" opacity="0.8"/><circle cx="385" cy="175" r="1.1" fill="white" opacity="0.6"/><circle cx="45" cy="225" r="1.3" fill="white" opacity="0.9"/><circle cx="115" cy="275" r="0.9" fill="white" opacity="0.4"/><circle cx="185" cy="215" r="2.1" fill="white" opacity="0.7"/><circle cx="265" cy="255" r="1" fill="white" opacity="0.8"/><circle cx="345" cy="235" r="1.5" fill="white" opacity="0.5"/><circle cx="395" cy="295" r="0.7" fill="white" opacity="0.9"/><circle cx="35" cy="315" r="1.9" fill="white" opacity="0.6"/><circle cx="85" cy="395" r="1.2" fill="white" opacity="0.8"/><circle cx="155" cy="335" r="0.8" fill="white" opacity="0.5"/><circle cx="235" cy="385" r="1.6" fill="white" opacity="0.9"/><circle cx="285" cy="315" r="1.1" fill="white" opacity="0.4"/><circle cx="365" cy="355" r="1.4" fill="white" opacity="0.7"/></svg>') repeat;
            animation: rotateStars 150s linear infinite;
            z-index: -1;
        }
        @keyframes rotateStars {
            from { transform: rotate(0deg); }
            to { transform: rotate(360deg); }
        }
        h2 {
            font-size: 2.8em;
            color: #ffffff;
            text-shadow: 0 0 10px #00a8ff, 0 0 20px #00a8ff;
            animation: pulseText 2.5s infinite alternate;
            margin-bottom: 10px;
        }
        @keyframes pulseText {
            from { text-shadow: 0 0 10px #00a8ff, 0 0 20px #00a8ff; }
            to { text-shadow: 0 0 15px #00a8ff, 0 0 30px #00a8ff, 0 0 45px #00a8ff; }
        }
        p {
            font-size: 1.1em;
            opacity: 0.9;
            margin-bottom: 30px;
        }
        input {
            padding: 15px;
            width: 80%;
            max-width: 350px;
            font-size: 16px;
            border-radius: 30px;
            border: 2px solid #333;
            background: rgba(255, 255, 255, 0.05);
            color: #fff;
            outline: none;
            transition: all 0.3s ease;
            backdrop-filter: blur(5px);
            box-shadow: 0 0 10px rgba(0, 168, 255, 0.1);
        }
        input::placeholder { color: #888; }
        input:focus {
            border-color: #00a8ff;
            box-shadow: 0 0 20px rgba(0, 168, 255, 0.5);
            transform: scale(1.02);
            background: rgba(255, 255, 255, 0.1);
       }
        button {
            padding: 15px 30px;
            font-size: 16px;
            font-weight: bold;
            cursor: pointer;
            background: linear-gradient(45deg, #00a8ff, #9c88ff);
            color: white;
            border: none;
            border-radius: 30px;
            margin-top: 15px;
            margin-left: 10px;
            transition: all 0.3s ease;
            box-shadow: 0 0 15px rgba(156, 136, 255, 0.4);
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        button:hover {
            transform: translateY(-3px) scale(1.05);
            box-shadow: 0 0 25px rgba(156, 136, 255, 0.8);
        }
        #resultado {
            margin-top: 40px;
            display: flex;
            justify-content: center;
        }
        .tarjeta-resultado {
            background: rgba(20, 20, 35, 0.85);
            padding: 30px;
            border-radius: 20px;
            border: 1px solid rgba(255, 255, 255, 0.1);
            backdrop-filter: blur(10px);
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.6), 0 0 20px rgba(0, 168, 255, 0.2);
            animation: popIn 0.6s cubic-bezier(0.175, 0.885, 0.32, 1.275) forwards;
            max-width: 400px;
            width: 90%;
            color: #fff;
        }
        @keyframes popIn {
            0% { opacity: 0; transform: translateY(40px) scale(0.9); }
            100% { opacity: 1; transform: translateY(0) scale(1); }
        }
        .tarjeta-resultado h3 { margin-top: 0; color: #9c88ff; font-size: 1.8em; text-shadow: 0 0 5px rgba(156, 136, 255, 0.5); }
        .tarjeta-resultado p { margin-bottom: 15px; font-size: 1.2em; }
        img {
            max-width: 180px;
            margin-top: 10px;
            box-shadow: 0 0 25px rgba(0, 168, 255, 0.3);
            border-radius: 12px;
            transition: transform 0.4s ease;
        }
        img:hover { transform: scale(1.08) rotate(2deg); box-shadow: 0 0 35px rgba(0, 168, 255, 0.5); }
        .cargando {
            font-size: 1.2em;
            color: #00a8ff;
            animation: parpadeo 1.5s infinite alternate;
        }
        @keyframes parpadeo {
            0% { opacity: 0.4; }
            100% { opacity: 1; text-shadow: 0 0 10px #00a8ff; }
        }
    </style></head><body>
    <h2>Buscador de Libros con IA</h2>
    <p>Escribe tu búsqueda (¡no importa si tiene faltas de ortografía!)</p>
    <input type="text" id="mensaje" placeholder="Ej: el cennor de los aniyos">
    <button onclick="buscarLibro()">Buscar</button>
    <div id="resultado"></div>
    <script>
        async function buscarLibro() {
            const mensaje = document.getElementById('mensaje').value;
            const divResultado = document.getElementById('resultado');
            if(!mensaje) return;
            divResultado.innerHTML = "<p class='cargando'>✨ Analizando con IA y viajando por el espacio para buscar el libro... 🚀</p>";
            try {
                // AQUÍ PONDREMOS LA URL DE TU N8N MÁS ADELANTE
                const webhookUrl = "https://n8n-k5d8.onrender.com/webhook/buscar-libro-pdf"; 
                const respuesta = await fetch(webhookUrl, {
                    method: "POST",
                    headers: { "Content-Type": "application/json" },
                    body: JSON.stringify({ mensaje: mensaje })
                });
                const datos = await respuesta.json();
                // Mostrar el resultado en la pantalla con el enlace directo
                divResultado.innerHTML = `
                    <div class="tarjeta-resultado">
                        <h3>${datos.titulo}</h3>
                        <p>¡Documento encontrado!</p>
                        <a href="${datos.enlace_pdf}" target="_blank" style="display: inline-block; padding: 10px 20px; background-color: #28a745; color: white; text-decoration: none; border-radius: 5px; margin-top: 10px; font-weight: bold; box-shadow: 0 0 15px rgba(40, 167, 69, 0.4);">📄 Abrir PDF Directo</a>
                    </div>
                `;
            } catch (error) {
                divResultado.innerHTML = "<div class='tarjeta-resultado'><p>🛸 Hubo un error de conexión con la IA en el espacio.</p></div>";
                console.error("Error en la petición:", error);
            }
        }
    </script></body></html>
