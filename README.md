!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Invitacion</title>
<style>
  body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #eb3131;
    color: white;
    text-align: center;
  }
  .hero {
    height: 100vh;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
  }
  button {
    padding: 15px 30px;
    border: none;
    border-radius: 10px;
    font-size: 18px;
    cursor: pointer;
  }
</style>
</head>

<body>

<section class="hero">
  <h1>¡La espera terminó!</h1>
  <p>¡Te invitamos a nuestro baby shower!</p>
  <h2 id="contador"></h2>
  <button onclick="window.open('https://wa.me/521234567890')">Confirmar asistencia</button>
</section>

<script>
  const fechaEvento = new Date("Julio 25, 2026 15:00:00").getTime();

  setInterval(() => {
    const ahora = new Date().getTime();
    const diferencia = fechaEvento - ahora;

    const dias = Math.floor(diferencia / (1000 * 60 * 60 * 24));
    const horas = Math.floor((diferencia % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));

    document.getElementById("contador").innerHTML = `${dias} días ${horas} horas`;
  }, 1000);
</script>

</body>
</html>
