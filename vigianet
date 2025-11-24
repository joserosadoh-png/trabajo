<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Vigianet</title>

  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 20px;

      background-image: url('Imagen/imagen/fondo_vigianet.jpg');
      background-size: cover;
      background-position: center;
      background-repeat: no-repeat;
      background-attachment: fixed;
      color: white;
    }

    h1 {
      font-size: 60px;
      color: white;
      text-shadow: 2px 2px 5px black;
    }

    p {
      max-width: 700px;
      margin: 0 auto;
      line-height: 1.6;
      font-size: 18px;
      text-shadow: 1px 1px 3px black;
    }

    img {
      display: block;
      margin: 20px auto;
      border-radius: 10px;
      box-shadow: 0 0 15px black;
    }

    /* BOTÓN DE BENEFICIOS */
    #btn-beneficios {
      background-color: #0078ff;
      border: none;
      padding: 12px 25px;
      color: white;
      font-size: 22px;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 20px;
      text-shadow: 1px 1px 3px black;
      box-shadow: 0 0 10px black;
    }

    #btn-beneficios:hover {
      background-color: #005fcc;
    }

    /* BENEFICIOS OCULTOS */
    .beneficios-container {
      display: none;
      text-align: left;
      margin: 20px auto;
      max-width: 700px;
    }

    .beneficios-container p {
      text-align: left;
      margin-bottom: 10px;
    }

    /* LOGO INSTAGRAM */
    .instagram-logo {
      position: absolute;
      top: 20px;
      right: 20px;
      width: 60px;
      cursor: pointer;
      filter: drop-shadow(0 0 5px black);
    }

    /* VIDEO */
    video {
      margin-top: 30px;
      width: 70%;
      border-radius: 10px;
      box-shadow: 0 0 15px black;
    }

    /* CAJA DE COMENTARIOS */
    .comentarios {
      max-width: 700px;
      margin: 30px auto;
      text-align: left;
    }

    .comentarios textarea {
      width: 100%;
      height: 120px;
      border-radius: 10px;
      padding: 10px;
      font-size: 16px;
      border: none;
    }

    .comentarios button {
      margin-top: 10px;
      padding: 10px 20px;
      background-color: #00aaff;
      border: none;
      color: white;
      font-size: 18px;
      border-radius: 8px;
      cursor: pointer;
      box-shadow: 0 0 10px black;
    }

    .comentarios button:hover {
      background-color: #0088cc;
    }

  </style>
</head>

<body>

  <!-- LOGO INSTAGRAM -->
  <a href="https://www.instagram.com/vigianetxpro?igsh=dXlzbXlzOTA4ZmEx" target="_blank">
    <img src="Imagen/imagen/fondo_instagram.jpg" alt="Instagram" class="instagram-logo">
  </a>

  <h1>Vigianet</h1>

  <img src="Imagen/imagen/vigianet.jpg" width="400" alt="Imagen de Vigianet">

  <h2><i>¡Tu red siempre vigilada, siempre segura!</i></h2>

  <p>
    Vigianet es un dispositivo avanzado de monitoreo y seguridad de red diseñado para proteger la
    infraestructura tecnológica de tu empresa. Supervisando el tráfico en tiempo real, detecta 
    amenazas, identifica fallos y mantiene la estabilidad de la red con la máxima precisión.
  </p>

  <!-- BOTÓN -->
  <button id="btn-beneficios">Beneficios principales</button>

  <!-- BENEFICIOS OCULTOS -->
  <div class="beneficios-container" id="beneficios">
    <p><i>1.- Diagnóstico automático: Detecta si la falla es interna o del proveedor en segundos.</i></p>
    <p><i>2.- Monitoreo constante de la red en tiempo real.</i></p>
    <p><i>3.- Historial de fallas: Guarda registros de caídas y problemas para análisis y reclamos.</i></p>
    <p><i>4.- Detección de interferencias Wi-Fi: Identifica congestión y optimiza el mejor canal automáticamente.</i></p>
    <p><i>5.- Reportes automáticos: Genera informes PDF/Excel listos para presentar al proveedor.</i></p>
    <p><i>6.- Soporte remoto: Recibe ayuda inmediata mediante un bot en WhatsApp.</i></p>
    <p><i>7.- Fácil y portátil: Es compacto y usable incluso por personas sin conocimientos técnicos.</i></p>
  </div>

  <!-- VIDEO DEL DISEÑO -->
  <h2 style="margin-top: 40px; text-shadow: 2px 2px 5px black;">¿Cómo se creó el diseño del equipo?</h2>

  <video controls>
    <source src="Videos/diseno_vigianet.mp4" type="video/mp4">
    Tu navegador no soporta la reproducción de video.
  </video>

  <!-- CONTADOR DE VISITAS -->
  <div id="contador-visitas">
    <h3 style="text-align:left; max-width:700px; margin:20px auto;">
      👁️ Visitas a la página: <span id="visitas"></span>
    </h3>
  </div>

  <!-- CAJA DE COMENTARIOS -->
  <div class="comentarios">
    <h3>Deja tu comentario</h3>
    <textarea placeholder="Escribe aquí..."></textarea>
    <button>Enviar</button>
  </div>

  <script>
    /* BOTÓN DE BENEFICIOS */
    document.getElementById("btn-beneficios").addEventListener("click", function () {
      const box = document.getElementById("beneficios");
      box.style.display = (box.style.display === "none" || box.style.display === "") 
        ? "block" 
        : "none";
    });

    /* CONTADOR DE VISITAS */
    let visitas = localStorage.getItem("contadorVigianet");

    if (visitas === null) {
      visitas = 1;
    } else {
      visitas = parseInt(visitas) + 1;
    }

    localStorage.setItem("contadorVigianet", visitas);

    document.getElementById("visitas").textContent = visitas;
  </script>

</body>
</html>
