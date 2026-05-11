<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Япония</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:Arial, sans-serif;
}

body{
    background:#ffffff;
    color:#111;
    scroll-behavior:smooth;
}

header{
    height:100vh;
    background:url('https://images.unsplash.com/photo-1549692520-acc6669e2f0c?q=80&w=1600') center/cover;
    display:flex;
    justify-content:center;
    align-items:center;
    text-align:center;
    color:white;
}

header .overlay{
    background:rgba(0,0,0,0.5);
    padding:40px;
    border-radius:15px;
}

header h1{
    font-size:70px;
    letter-spacing:5px;
}

header p{
    margin-top:15px;
    font-size:24px;
}

nav{
    position:sticky;
    top:0;
    background:white;
    padding:15px;
    display:flex;
    justify-content:center;
    gap:25px;
    border-bottom:1px solid #ddd;
    z-index:1000;
}

nav a{
    text-decoration:none;
    color:#d6001c;
    font-weight:bold;
    transition:0.3s;
}

nav a:hover{
    color:black;
}

section{
    padding:80px 10%;
}

.section-title{
    font-size:40px;
    margin-bottom:30px;
    color:#d6001c;
    text-align:center;
}

.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:25px;
}

.card{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,0.1);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card-content{
    padding:20px;
}

.card-content h3{
    margin-bottom:10px;
    color:#d6001c;
}

.card-content p{
    color:#555;
    line-height:1.5;
}

.banner{
    height:300px;
    border-radius:20px;
    background-size:cover;
    background-position:center;
    margin-bottom:50px;
}

footer{
    background:#111;
    color:white;
    text-align:center;
    padding:30px;
    margin-top:50px;
}
</style>
</head>

<body>

<header>
    <div class="overlay">
        <h1>ЯПОНИЯ</h1>
        <p>Страна традиций и технологий</p>
    </div>
</header>

<nav>
    <a href="#culture">Культура</a>
    <a href="#places">Места</a>
    <a href="#food">Кухня</a>
    <a href="#anime">Аниме</a>
    <a href="#tech">Технологии</a>
</nav>

<section id="culture">
    <div class="banner" style="background-image:url('https://images.unsplash.com/photo-1528164344705-47542687000d?q=80&w=1600');"></div>

    <h2 class="section-title">Культура Японии</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1513407030348-c983a97b98d8?q=80&w=1200">
            <div class="card-content">
                <h3>Кимоно</h3>
                <p>Традиционная японская одежда с многовековой историей.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1492571350019-22de08371fd3?q=80&w=1200">
            <div class="card-content">
                <h3>Чайная церемония</h3>
                <p>Символ спокойствия, уважения и гармонии.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1511426463457-0571e247d816?q=80&w=1200">
            <div class="card-content">
                <h3>Боевые искусства</h3>
                <p>Карате и дзюдо известны по всему миру.</p>
            </div>
        </div>
    </div>
</section>

<section id="places">
    <div class="banner" style="background-image:url('https://images.unsplash.com/photo-1493976040374-85c8e12f0c0e?q=80&w=1600');"></div>

    <h2 class="section-title">Достопримечательности</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1570459027562-4a916cc6113f?q=80&w=1200">
            <div class="card-content">
                <h3>Фудзи</h3>
                <p>Главный символ Японии и самая известная гора страны.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1545569341-9eb8b30979d9?q=80&w=1200">
            <div class="card-content">
                <h3>Киото</h3>
                <p>Город древних храмов и традиционной архитектуры.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1536098561742-ca998e48cbcc?q=80&w=1200">
            <div class="card-content">
                <h3>Токио</h3>
                <p>Современный мегаполис с неоновыми улицами.</p>
            </div>
        </div>
    </div>
</section>

<section id="food">
    <div class="banner" style="background-image:url('https://images.unsplash.com/photo-1579871494447-9811cf80d66c?q=80&w=1600');"></div>

    <h2 class="section-title">Японская кухня</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1579584425555-c3ce17fd4351?q=80&w=1200">
            <div class="card-content">
                <h3>Суши</h3>
                <p>Самое популярное японское блюдо в мире.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1557872943-16a5ac26437e?q=80&w=1200">
            <div class="card-content">
                <h3>Рамен</h3>
                <p>Лапша с ароматным бульоном и мясом.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1604908176997-431db59711f1?q=80&w=1200">
            <div class="card-content">
                <h3>Темпура</h3>
                <p>Овощи и морепродукты в хрустящем кляре.</p>
            </div>
        </div>
    </div>
</section>

<section id="anime">
    <div class="banner" style="background-image:url('https://images.unsplash.com/photo-1503899036084-c55cdd92da26?q=80&w=1600');"></div>

    <h2 class="section-title">Аниме</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1518709268805-4e9042af2176?q=80&w=1200">
            <div class="card-content">
                <h3>Naruto</h3>
                <p>Один из самых популярных аниме-сериалов.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1480714378408-67cf0d13bc1b?q=80&w=1200">
            <div class="card-content">
                <h3>One Piece</h3>
                <p>Легендарное приключение пиратов.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=1200">
            <div class="card-content">
                <h3>Манга</h3>
                <p>Японские комиксы, популярные во всём мире.</p>
            </div>
        </div>
    </div>
</section>

<section id="tech">
    <div class="banner" style="background-image:url('https://images.unsplash.com/photo-1549693578-d683be217e58?q=80&w=1600');"></div>

    <h2 class="section-title">Технологии</h2>

    <div class="cards">
        <div class="card">
            <img src="https://images.unsplash.com/photo-1485827404703-89b55fcc595e?q=80&w=1200">
            <div class="card-content">
                <h3>Роботы</h3>
                <p>Япония — мировой лидер робототехники.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1492144534655-ae79c964c9d7?q=80&w=1200">
            <div class="card-content">
                <h3>Автомобили</h3>
                <p>Toyota и другие бренды известны по всему миру.</p>
            </div>
        </div>

        <div class="card">
            <img src="https://images.unsplash.com/photo-1518770660439-4636190af475?q=80&w=1200">
            <div class="card-content">
                <h3>Электроника</h3>
                <p>Японские технологии изменили современный мир.</p>
            </div>
        </div>
    </div>
</section>

<footer>
    <h3>Япония © 2026</h3>
    <p>Современный сайт о культуре, кухне и технологиях Японии</p>
</footer>

</body>
</html>
