# Powerfit
Web fitness workout 
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<title>PowerFit Pro</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;600&display=swap" rel="stylesheet">

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Poppins', sans-serif;
    background: #0a0a0a;
    color: white;
}

header {
    display: flex;
    justify-content: space-between;
    padding: 20px 40px;
    background: rgba(0,0,0,0.8);
    position: fixed;
    width: 100%;
}

.logo {
    color: #00ff88;
    font-size: 24px;
    font-weight: bold;
}

nav a {
    margin-left: 20px;
    color: white;
    text-decoration: none;
}

.hero {
    height: 100vh;
    background: url('https://images.unsplash.com/photo-1599058917212-d750089bc07e') center/cover;
    display: flex;
    justify-content: center;
    align-items: center;
    text-align: center;
}

.hero h1 {
    font-size: 60px;
}

.hero p {
    margin: 20px 0;
}

.btn {
    padding: 15px 30px;
    background: #00ff88;
    color: black;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
}

.section {
    padding: 80px 20px;
    text-align: center;
}

.cards {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.card {
    background: #111;
    padding: 25px;
    width: 260px;
    border-radius: 15px;
    transition: 0.3s;
}

.card:hover {
    transform: scale(1.05);
    background: #00ff88;
    color: black;
}

footer {
    text-align: center;
    padding: 30px;
    background: black;
    color: #777;
}
</style>
</head>

<body>

<header>
    <div class="logo">💪 PowerFit Pro</div>
    <nav>
        <a href="#">Accueil</a>
        <a href="#">Programmes</a>
        <a href="#">Nutrition</a>
        <a href="#">Contact</a>
    </nav>
</header>

<section class="hero">
    <div>
        <h1>Deviens une machine 🔥</h1>
        <p>Musculation, nutrition et motivation</p>
        <a href="#" class="btn">Rejoindre</a>
    </div>
</section>

<section class="section">
    <h2>Programmes</h2>
    <div class="cards">
        <div class="card">
            <h3>🔥 Débutant</h3>
            <p>Apprends les bases</p>
        </div>
        <div class="card">
            <h3>💪 Prise de masse</h3>
            <p>Gagne du muscle rapidement</p>
        </div>
        <div class="card">
            <h3>⚡ Sèche</h3>
            <p>Perds du gras efficacement</p>
        </div>
    </div>
</section>

<section class="section">
    <h2>Motivation</h2>
    <p>“No pain, no gain.”</p>
</section>

<footer>
    © 2026 PowerFit Pro
</footer>

</body>
</html>
