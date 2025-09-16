<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ACE Tournaments</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;700&display=swap" rel="stylesheet">
</head>
<body>
    <header>
        <div class="container">
            <h1>ACE Tournaments</h1>
            <nav>
                <ul>
                    <li><a href="#about">Nosotros</a></li>
                    <li><a href="#events">Eventos</a></li>
                    <li><a href="#register">Registro</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main>
        <section id="hero" class="hero">
            <div class="container">
                <h2>Tu victoria comienza aquí.</h2>
                <p>Organizamos eventos deportivos de élite para atletas como tú. Únete a la competencia y demuestra tu talento.</p>
                <a href="#register" class="cta-button">¡Regístrate ahora!</a>
            </div>
        </section>

        <section id="about" class="about-section">
            <div class="container">
                <h3>Sobre nosotros</h3>
                <p>En ACE Tournaments, creemos en la pasión por el deporte. Nuestro objetivo es crear torneos justos, emocionantes y bien organizados que te permitan rendir al máximo.</p>
            </div>
        </section>

        <section id="events" class="events-section">
            <div class="container">
                <h3>Próximos eventos</h3>
                <div class="event-card">
                    <h4>Torneo de Fútbol ⚽</h4>
                    <p>**Fecha:** 15 de octubre</p>
                    <p>**Lugar:** Estadio Municipal</p>
                    <a href="#register" class="cta-button small">Regístrate</a>
                </div>
                <div class="event-card">
                    <h4>Maratón 🏃‍♂️</h4>
                    <p>**Fecha:** 25 de noviembre</p>
                    <p>**Lugar:** Parque Central</p>
                    <a href="#register" class="cta-button small">Regístrate</a>
                </div>
            </div>
        </section>

        <section id="register" class="register-section">
            <div class="container">
                <h3>Registro para eventos</h3>
                <p>Completa el formulario a continuación para asegurar tu lugar en nuestro próximo torneo. ¡Te esperamos!</p>
                <form id="registrationForm">
                    <label for="name">Nombre completo</label>
                    <input type="text" id="name" name="name" required>

                    <label for="email">Correo electrónico</label>
                    <input type="email" id="email" name="email" required>

                    <label for="event">Selecciona el evento</label>
                    <select id="event" name="event" required>
                        <option value="">Selecciona...</option>
                        <option value="futbol">Torneo de Fútbol</option>
                        <option value="maraton">Maratón</option>
                    </select>

                    <button type="submit">Enviar registro</button>
                </form>
            </div>
        </section>
    </main>

    <footer>
        <div class="container">
            <p>&copy; 2025 ACE Tournaments. Todos los derechos reservados.</p>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>

/* General y reseteo */
:root {
    --primary-color: #007BFF;
    --secondary-color: #2c3e50;
    --background-color: #f4f7f6;
    --text-color: #333;
    --card-background: #fff;
    --border-radius: 8px;
    --transition-speed: 0.3s ease;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    font-family: 'Montserrat', sans-serif;
    line-height: 1.6;
    color: var(--text-color);
    background-color: var(--background-color);
    scroll-behavior: smooth;
}

.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Encabezado y navegación */
header {
    background: var(--card-background);
    color: var(--secondary-color);
    padding: 1rem 0;
    position: sticky;
    top: 0;
    z-index: 1000;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
}

header .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

header h1 {
    font-size: 1.8rem;
    margin: 0;
}

header nav ul {
    list-style: none;
    display: flex;
}

header nav ul li {
    margin-left: 20px;
}

header nav a {
    color: var(--secondary-color);
    text-decoration: none;
    font-weight: 700;
    transition: color var(--transition-speed);
}

header nav a:hover {
    color: var(--primary-color);
}

/* Secciones de contenido */
section {
    padding: 60px 0;
}

.hero {
    text-align: center;
    background: var(--primary-color);
    color: #fff;
    padding: 100px 0;
}

.hero h2 {
    font-size: 3rem;
    margin-bottom: 10px;
}

.hero p {
    font-size: 1.2rem;
    max-width: 600px;
    margin: 0 auto 30px;
}

.cta-button {
    display: inline-block;
    background: var(--secondary-color);
    color: #fff;
    padding: 12px 25px;
    border-radius: var(--border-radius);
    text-decoration: none;
    font-weight: 700;
    transition: background var(--transition-speed);
}

.cta-button:hover {
    background: #4a6681;
}

.cta-button.small {
    padding: 8px 15px;
    font-size: 0.9rem;
}

.about-section, .events-section, .register-section {
    background: var(--card-background);
    margin: 40px auto;
    border-radius: var(--border-radius);
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
}

h3 {
    text-align: center;
    font-size: 2rem;
    margin-bottom: 20px;
}

/* Tarjetas de evento */
.event-card {
    background: var(--background-color);
    padding: 20px;
    border-radius: var(--border-radius);
    margin-top: 20px;
    box-shadow: inset 0 2px 5px rgba(0, 0, 0, 0.05);
}

.event-card h4 {
    margin-bottom: 10px;
    color: var(--primary-color);
}

/* Formulario de registro */
#registrationForm {
    max-width: 500px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 15px;
}

#registrationForm label {
    font-weight: 700;
}

#registrationForm input,
#registrationForm select {
    width: 100%;
    padding: 10px;
    border: 1px solid #ddd;
    border-radius: var(--border-radius);
    font-family: inherit;
    font-size: 1rem;
}

#registrationForm button {
    background: var(--primary-color);
    color: #fff;
    border: none;
    padding: 12px;
    font-size: 1rem;
    font-weight: 700;
    cursor: pointer;
    border-radius: var(--border-radius);
    transition: background var(--transition-speed);
}

#registrationForm button:hover {
    background: #0056b3;
}

/* Pie de página */
footer {
    background: var(--secondary-color);
    color: #fff;
    text-align: center;
    padding: 20px 0;
}

document.addEventListener('DOMContentLoaded', () => {
    const registrationForm = document.getElementById('registrationForm');

    registrationForm.addEventListener('submit', (e) => {
        e.preventDefault(); // Evita que el formulario se envíe de forma tradicional

        // Obtener los valores del formulario
        const name = document.getElementById('name').value;
        const email = document.getElementById('email').value;
        const event = document.getElementById('event').value;

        // Validar que se haya seleccionado un evento
        if (!event) {
            alert('Por favor, selecciona un evento para registrarte.');
            return;
        }

        // Simular el envío del formulario (aquí se podría enviar a un servidor)
        console.log(`Registro recibido:
        Nombre: ${name}
        Email: ${email}
        Evento: ${event}`);

        // Mostrar un mensaje de éxito al usuario
        alert(`¡Gracias, ${name}! Tu registro para el evento ha sido enviado con éxito. Te hemos enviado una confirmación a ${email}.`);

        // Resetear el formulario después del envío
        registrationForm.reset();
    });
});
