<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Моя страница</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header class="header">
        <div class="container header__inner">
            <a href="#" class="logo">MySite</a>
            <nav class="nav">
                <a href="#about">О нас</a>
                <a href="#services">Услуги</a>
                <a href="#contacts">Контакты</a>
            </nav>
        </div>
    </header>

    <main>
        <section class="hero">
            <div class="container">
                <h1>Добро пожаловать</h1>
                <p>Это простая адаптивная страница для старта.</p>
                <a href="#services" class="btn">Подробнее</a>
            </div>
        </section>

        <section class="section" id="services">
            <div class="container">
                <h2>Услуги</h2>
                <div class="cards">
                    <article class="card">
                        <h3>Первая</h3>
                        <p>Краткое описание первой услуги.</p>
                    </article>
                    <article class="card">
                        <h3>Вторая</h3>
                        <p>Краткое описание второй услуги.</p>
                    </article>
                    <article class="card">
                        <h3>Третья</h3>
                        <p>Краткое описание третьей услуги.</p>
                    </article>
                </div>
            </div>
        </section>
    </main>

    <footer class="footer" id="contacts">
        <div class="container">
            <p>© 2026 MySite. Все права защищены.</p>
        </div>
    </footer>
</body>
</html>
