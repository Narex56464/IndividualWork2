* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
    color: #222;
}

.container {
    max-width: 1100px;
    margin: 0 auto;
    padding: 0 20px;
}

.header {
    background: #1f2937;
    color: #fff;
}

.header__inner {
    display: flex;
    justify-content: space-between;
    align-items: center;
    height: 64px;
}

.logo {
    color: #fff;
    font-size: 24px;
    font-weight: bold;
    text-decoration: none;
}

.nav a {
    color: #fff;
    text-decoration: none;
    margin-left: 20px;
}

.nav a:hover {
    color: #38bdf8;
}

.hero {
    background: linear-gradient(135deg, #0ea5e9, #6366f1);
    color: #fff;
    text-align: center;
    padding: 100px 0;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 16px;
}

.hero p {
    margin-bottom: 24px;
}

.btn {
    display: inline-block;
    background: #fff;
    color: #1f2937;
    padding: 12px 28px;
    border-radius: 6px;
    text-decoration: none;
    font-weight: bold;
    transition: transform 0.2s;
}

.btn:hover {
    transform: translateY(-2px);
}

.section {
    padding: 60px 0;
}

.section h2 {
    text-align: center;
    margin-bottom: 32px;
}

.cards {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
}

.card {
    padding: 24px;
    border: 1px solid #e5e7eb;
    border-radius: 10px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
}

.card h3 {
    margin-bottom: 8px;
}

.footer {
    background: #1f2937;
    color: #fff;
    text-align: center;
    padding: 24px 0;
}

@media (max-width: 768px) {
    .cards {
        grid-template-columns: 1fr;
    }

    .header__inner {
        flex-direction: column;
        height: auto;
        padding: 12px 0;
    }

    .hero h1 {
        font-size: 30px;
    }
}
