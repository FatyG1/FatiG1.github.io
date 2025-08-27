# FatiG1.github.io
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Bautizo de [Nombre del Bebé]</title>
    <style>
        /* --- Estilos Generales --- */
        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: #f4f7f6;
            color: #555;
            margin: 0;
            padding: 20px;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        /* --- Contenedor Principal de la Invitación --- */
        .invitacion-container {
            background-color: #ffffff;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.1);
            max-width: 600px;
            width: 100%;
            text-align: center;
            overflow: hidden;
            border-top: 8px solid #a0c4ff; /* Un toque de color azul bebé */
        }

        /* --- Encabezado --- */
        .header {
            padding: 30px 20px;
        }

        .header h1 {
            font-size: 2.5em;
            color: #333;
            margin: 0;
            font-weight: 300;
        }

        .header h2 {
            font-size: 1.5em;
            color: #888;
            margin-top: 10px;
            font-weight: 400;
        }
        
        /* --- Imagen del Bebé --- */
        .bebe-foto {
            width: 150px;
            height: 150px;
            border-radius: 50%; /* Foto redonda */
            object-fit: cover;
            border: 5px solid #ffffff;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            margin-top: 20px;
        }

        /* --- Sección de Detalles del Evento --- */
        .detalles {
            padding: 20px 30px;
            background-color: #fdfdfd;
            border-top: 1px solid #eee;
            border-bottom: 1px solid #eee;
        }

        .detalles h3 {
            font-size: 1.4em;
            color: #a0c4ff;
            margin-top: 0;
            margin-bottom: 20px;
            border-bottom: 2px solid #eef;
            padding-bottom: 10px;
        }

        .detalles p {
            font-size: 1.1em;
            line-height: 1.6;
            margin: 10px 0;
        }
        
        .detalles strong {
            color: #333;
        }

        /* --- Sección de Confirmación (RSVP) --- */
        .rsvp {
            padding: 30px 20px;
        }

        .rsvp p {
            font-size: 1em;
            margin-bottom: 25px;
        }
        
        .rsvp-button {
            display: inline-block;
            background-color: #4CAF50; /* Color verde para la confirmación */
            color: white;
            padding: 15px 35px;
            text-decoration: none;
            border-radius: 50px; /* Botón con bordes redondeados */
            font-size: 1.2em;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.2s;
        }

        .rsvp-button:hover {
            background-color: #45a049;
            transform: scale(1.05);
        }

        /* --- Pie de Página --- */
        .footer {
            padding: 20px;
            font-size: 0.9em;
            color: #999;
            background-color: #fafafa;
        }

    </style>
</head>
<body>

    <div class="invitacion-container">

        <div class="header">
            <h2>Estás invitado a mi</h2>
            <h1>Bautizo</h1>
        </div>
        
        <img src="URL_DE_LA_FOTO_AQUI" alt="Foto del bebé" class="bebe-foto">

        <div class="header">
            <h1>[Nombre Completo del Bebé]</h1>
        </div>

        <div class="detalles">
            <p>
                Mis papás, <strong>[Nombre del Padre]</strong> y <strong>[Nombre de la Madre]</strong>,
                <br>y mis padrinos, <strong>[Nombre del Padrino]</strong> y <strong>[Nombre de la Madrina]</strong>,
                <br>tienen el placer de invitarte a la ceremonia de mi bautizo.
            </p>
            
            <h3>Ceremonia</h3>
            <p>
                <strong>Fecha:</strong> Sábado, 26 de Octubre de 2025<br>
                <strong>Hora:</strong> 12:00 PM<br>
                <strong>Lugar:</strong> Parroquia [Nombre de la Iglesia]<br>
                <strong>Dirección:</strong> [Dirección de la Iglesia]
            </p>

            <h3>Celebración</h3>
            <p>
                Después de la ceremonia, nos encantaría que nos acompañaras a celebrar.
                <br>
                <strong>Hora:</strong> 2:00 PM<br>
                <strong>Lugar:</strong> Salón/Restaurante [Nombre del Lugar]<br>
                <strong>Dirección:</strong> [Dirección del Lugar de Celebración]
            </p>
        </div>

        <div class="rsvp">
            <h2>Confirmación de Asistencia</h2>
            <p>Por favor, confirma tu asistencia antes del [Fecha Límite] para ayudarnos a organizar mejor.</p>
            <a href="https://forms.gle/fT6uGrjXfp16qoma7" target="_blank" class="rsvp-button">Confirmar Asistencia</a>
        </div>

        <div class="footer">
            <p>¡Esperamos contar contigo para celebrar este día tan especial!</p>
        </div>

    </div>

</body>
</html>
