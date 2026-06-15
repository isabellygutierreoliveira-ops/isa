# isa
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Do Campo ao Copo: A Jornada do Malte em Guarapuava</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <a href="#conteudo-principal" class="sr-only">Pular para o conteúdo principal</a>

    <div class="barra-acessibilidade" role="complementary" aria-label="Ferramentas de Acessibilidade">
        <button id="btn-diminuir-fonte" aria-label="Diminuir tamanho da fonte">A-</button>
        <button id="btn-aumentar-fonte" aria-label="Aumentar tamanho da fonte">A+</button>
        <button id="btn-contraste" aria-label="Alternar modo de alto contraste">🌓 Alto Contraste</button>
    </div>

    <header>
        <div class="container header-content">
            <div class="logo">
                <img src="img/logo.png" alt="Logo Do Campo ao Copo">
            </div>
            <button id="btn-menu-mobile" aria-expanded="false" aria-controls="menu-principal" aria-label="Abrir menu de navegação">
                ☰
            </button>
            <nav id="menu-principal">
                <ul>
                    <li><a href="#inicio">Início</a></li>
                    <li><a href="#jornada">A Jornada</a></li>
                    <li><a href="#galeria">Galeria</a></li>
                    <li><a href="#sustentabilidade">Sustentabilidade</a></li>
                    <li><a href="#quiz">Quiz</a></li>
                    <li><a href="HQ/hq.html">História em Quadrinhos</a></li>
                </ul>
            </nav>
        </div>
    </header>

    <main id="conteudo-principal">
        <section id="inicio" class="hero" style="background-image: url('img/Hero.png');">
            <div class="container hero-texto">
                <h1>Do Campo ao Copo</h1>
                <p>A Jornada do Malte em Guarapuava: Equilíbrio entre produção e meio ambiente.</p>
                <button id="btn-explorar">Explorar a Jornada</button>
            </div>
        </section>

        <section id="jornada" class="container secao">
            <h2>A Jornada da Cevada ao Malte</h2>
            <div class="grid-jornada">
                <article class="passo-jornada">
                    <img src="img/Campo.png" alt="Plantação de cevada verdejante sob manejo sustentável em Guarapuava">
                    <h3>1. O Cultivo no Campo</h3>
                    <p>Tudo começa no campo, onde a tecnologia apoia o manejo responsável do solo e o uso consciente da água.</p>
                </article>
                <article class="passo-jornada">
                    <img src="img/Malte.png" alt="Grãos de cevada passando pelo processo de malteação na indústria">
                    <h3>2. A Transformação em Malte</h3>
                    <p>Na indústria, os grãos são processados de forma eficiente e inovadora para se transformarem em malte de alta qualidade.</p>
                </article>
                <article class="passo-jornada">
                    <img src="img/Cidade.png" alt="Silhueta da cidade de Guarapuava integrada ao fluxo logístico do agronegócio">
                    <h3>3. Conexão com a Cidade</h3>
                    <p>O produto final movimenta a economia urbana, conectando diretamente o produtor rural ao consumidor.</p>
                </article>
            </div>

            <div class="curiosidade-box">
                <h3>💡 Você sabia?</h3>
                <p id="texto-curiosidade">Clique no botão abaixo para descobrir uma curiosidade sobre a cevada e o malte!</p>
                <button id="btn-curiosidade">Nova Curiosidade</button>
            </div>
        </section>

        <section id="galeria" class="container secao">
            <h2>Galeria Interativa</h2>
            <div class="carrossel" role="region" aria-label="Carrossel de Imagens do Projeto">
                <div class="carrossel-slides">
                    <div class="slide ativo">
                        <img src="img/Campo.png" alt="Lavoura de cevada em crescimento">
                    </div>
                    <div class="slide">
                        <img src="img/Malte.png" alt="Processo de beneficiamento industrial">
                    </div>
                    <div class="slide">
                        <img src="img/Cidade.png" alt="Desenvolvimento urbano integrado ao campo">
                    </div>
                </div>
                <button class="carrossel-btn prev" aria-label="Imagem anterior">❮</button>
                <button class="carrossel-btn next" aria-label="Próxima imagem">❯</button>
            </div>
        </section>

        <section id="sustentabilidade" class="container secao">
            <h2>Práticas de Sustentabilidade</h2>
            <div class="cards-sustentabilidade">
                <div class="card">
                    <button class="card-header" aria-expanded="false">
                        <span>🌱 Manejo Responsável do Solo</span>
                        <span class="icone">+</span>
                    </button>
                    <div class="card-content" hidden>
                        <p>Uso de rotação de culturas e plantio direto para preservar os nutrientes da terra e evitar a erosão em Guarapuava.</p>
                    </div>
                </div>
                <div class="card">
                    <button class="card-header" aria-expanded="false">
                        <span>💧 Uso Consciente da água</span>
                        <span class="icone">+</span>
                    </button>
                    <div class="card-content" hidden>
                        <p>Sistemas de irrigação monitorados por dados climáticos que evitam o desperdício desse recurso vital.</p>
                    </div>
                </div>
            </div>
        </section>

        <section class="container secao video-section">
            <h2>Vídeo Educativo: A Cadeia Produtiva</h2>
            <div class="video-container">
                <video controls poster="img/Hero.png">
                    <source src="img/Clipe.mp4" type="video/mp4">
                    Seu navegador não suporta a reprodução de vídeos.
                </video>
            </div>
        </section>

        <section id="quiz" class="container secao">
            <h2>🧠 Desafio do Conhecimento (Quiz)</h2>
            <div id="quiz-container">
                </div>
            <button id="btn-enviar-quiz" style="display:none;">Enviar Respostas</button>
            <div id="resultado-quiz"></div>
        </section>
    </main>

    <footer>
        <div class="container footer-content">
            <p>&copy; 2026 - Concurso Agrinho. Desenvolvido para fins educacionais.</p>
            <div class="redes-sociais">
                <a href="#"><img src="img/github.png" alt="GitHub do Projeto"></a>
                <a href="#"><img src="img/instagram.png" alt="Instagram Institucional"></a>
            </div>
        </div>
    </footer>

    <script src="script.js"></script>
</body>
</html>
/* Variáveis de Cores (Paleta Sustentável) */
:root {
    --cor-primaria: #2e7d32;
    --cor-secundaria: #f9a825;
    --cor-fundo: #fafafa;
    --cor-texto: #333333;
    --cor-card-fundo: #ffffff;
    --fonte-base: 16px;
}

/* Modo de Alto Contrastes */
body.alto-contraste {
    --cor-primaria: #ffff00;
    --cor-secundaria: #00ffff;
    --cor-fundo: #000000;
    --cor-texto: #ffffff;
    --cor-card-fundo: #121212;
}

/* Resets e Configurações Básicas */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    font-size: var(--fonte-base);
    background-color: var(--cor-fundo);
    color: var(--cor-texto);
    line-height: 1.6;
    transition: background 0.3s, color 0.3s;
}

.container {
    width: 90%;
    max-width: 1200px;
    margin: 0 auto;
}

.secao {
    padding: 60px 0;
}

h2 {
    text-align: center;
    margin-bottom: 40px;
    color: var(--cor-primaria);
}

/* Elemento Oculto (Acessibilidade Leitores de Tela) */
.sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0, 0, 0, 0);
    border: 0;
}

/* Barra de Acessibilidade */
.barra-acessibilidade {
    background-color: #333;
    padding: 10px;
    text-align: right;
}
.barra-acessibilidade button {
    background: none;
    border: 1px solid #fff;
    color: #fff;
    padding: 5px 10px;
    margin-left: 10px;
    cursor: pointer;
    border-radius: 4px;
}

/* Header & Menu */
header {
    background-color: var(--cor-card-fundo);
    box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    position: sticky;
    top: 0;
    z-index: 1000;
}
.header-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 0;
}
.logo img {
    height: 50px;
}
nav ul {
    display: flex;
    list-style: none;
}
nav ul li a {
    color: var(--cor-texto);
    text-decoration: none;
    padding: 10px 15px;
    font-weight: bold;
}
nav ul li a:hover {
    color: var(--cor-primaria);
}
#btn-menu-mobile {
    display: none;
    font-size: 24px;
    background: none;
    border: none;
    color: var(--cor-texto);
    cursor: pointer;
}

/* Hero Section */
.hero {
    background-size: cover;
    background-position: center;
    height: 70vh;
    display: flex;
    align-items: center;
    position: relative;
}
.hero::before {
    content: '';
    position: absolute;
    top:0; left:0; right:0; bottom:0;
    background: rgba(0,0,0,0.5);
}
.hero-texto {
    position: relative;
    color: #fff;
    text-align: center;
}
.hero-texto h1 { font-size: 3rem; margin-bottom: 20px; }
.hero-texto button {
    background-color: var(--cor-secundaria);
    border: none; padding: 12px 30px;
    font-size: 1rem; cursor: pointer; font-weight: bold;
    margin-top: 20px; border-radius: 5px;
}

/* Grid da Jornada */
.grid-jornada {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 30px;
}
.passo-jornada {
    background: var(--cor-card-fundo);
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 4px 6px rgba(0,0,0,0.05);
    text-align: center;
}
.passo-jornada img {
    width: 100%;
    height: 200px;
    object-fit: cover;
    border-radius: 6px;
    margin-bottom: 15px;
}

/* Box de Curiosidades */
.curiosidade-box {
    margin-top: 50px;
    background: var(--cor-primaria);
    color: #fff;
    padding: 30px;
    border-radius: 8px;
    text-align: center;
}
.curiosidade-box button {
    background: var(--cor-card-fundo);
    color: var(--cor-texto);
    border: none; padding: 10px 20px; margin-top: 15px;
    cursor: pointer; font-weight: bold; border-radius: 4px;
}

/* Carrossel de Imagens */
.carrossel {
    position: relative;
    max-width: 800px;
    margin: 0 auto;
    overflow: hidden;
    border-radius: 8px;
}
.carrossel-slides {
    display: flex;
    transition: transform 0.5s ease-in-out;
}
.slide {
    min-width: 100%;
    display: none;
}
.slide.ativo {
    display: block;
}
.slide img {
    width: 100%;
    height: 450px;
    object-fit: cover;
}
.carrossel-btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    background: rgba(0,0,0,0.6);
    color: #fff; border: none; padding: 15px;
    cursor: pointer; font-size: 18px;
}
.carrossel-btn.prev { left: 10px; }
.carrossel-btn.next { right: 10px; }

/* Cards Expansíveis (Sustentabilidade) */
.cards-sustentabilidade .card {
    background: var(--cor-card-fundo);
    margin-bottom: 15px;
    border-radius: 6px;
    overflow: hidden;
    box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}
.card-header {
    width: 100%;
    display: flex;
    justify-content: space-between;
    padding: 20px;
    background: none; border: none;
    font-size: 1.1rem; font-weight: bold;
    color: var(--cor-texto); cursor: pointer;
    text-align: left;
}
.card-content {
    padding: 0 20px 20px 20px;
}

/* Área do Vídeo */
.video-container {
    max-width: 800px;
    margin: 0 auto;
}
.video-container video {
    width: 100%;
    border-radius: 8px;
}

/* Quiz Style */
.questao-quiz {
    background: var(--cor-card-fundo);
    padding: 20px;
    border-radius: 6px;
    margin-bottom: 20px;
}
.alternativas-quiz label {
    display: block;
    padding: 10px;
    background: var(--cor-fundo);
    margin-top: 10px;
    border-radius: 4px;
    cursor: pointer;
}
#btn-enviar-quiz {
    background: var(--cor-primaria);
    color: #fff; border: none; padding: 12px 25px;
    font-size: 1rem; cursor: pointer; border-radius: 4px;
    display: block; margin: 20px auto;
}
#resultado-quiz {
    text-align: center;
    font-size: 1.2rem;
    font-weight: bold;
    margin-top: 20px;
}

/* Footer */
footer {
    background: #222;
    color: #fff;
    padding: 30px 0;
    margin-top: 60px;
}
.footer-content {
    display: flex;
    justify-content: space-between;
    align-items: center;
}
.redes-sociais img {
    height: 30px;
    margin-left: 15px;
}

/* Responsividade (Media Queries) */
@media (max-width: 768px) {
    #btn-menu-mobile { display: block; }
    nav {
        display: none;
        width: 100%;
        position: absolute;
        top: 100%; left: 0;
        background: var(--cor-card-fundo);
        box-shadow: 0 4px 6px rgba(0,0,0,0.1);
    }
    nav.ativo { display: block; }
    nav ul { flex-direction: column; }
    nav ul li a { display: block; padding: 15px; text-align: center; }
    .header-content { position: relative; }
    .footer-content { flex-direction: column; gap: 20px; text-align: center; }
    .hero-texto h1 { font-size: 2rem; }
    .slide img { height: 300px; }
}
document.addEventListener("DOMContentLoaded", () => {
    
    // --- 1. MENU RESPONSIVO ---
    const btnMenuMobile = document.getElementById("btn-menu-mobile");
    const menuPrincipal = document.getElementById("menu-principal");

    btnMenuMobile.addEventListener("click", () => {
        const isActive = menuPrincipal.classList.toggle("ativo");
        btnMenuMobile.setAttribute("aria-expanded", isActive);
    });

    // Fechar menu mobile se redimensionar para tela grande ou apertar Escape
    window.addEventListener("keydown", (e) => {
        if (e.key === "Escape" && menuPrincipal.classList.contains("ativo")) {
            menuPrincipal.classList.remove("ativo");
            btnMenuMobile.setAttribute("aria-expanded", "false");
            btnMenuMobile.focus();
        }
    });

    // --- 2. ACESSIBILIDADE: FONTE E CONTRASTE ---
    const rootElement = document.documentElement;
    let tamanhoFonteAtual = 16;

    document.getElementById("btn-aumentar-fonte").addEventListener("click", () => {
        if (tamanhoFonteAtual < 24) {
            tamanhoFonteAtual += 2;
            rootElement.style.setProperty("--fonte-base", `${tamanhoFonteAtual}px`);
        }
    });

    document.getElementById("btn-diminuir-fonte").addEventListener("click", () => {
        if (tamanhoFonteAtual > 12) {
            tamanhoFonteAtual -= 2;
            rootElement.style.setProperty("--fonte-base", `${tamanhoFonteAtual}px`);
        }
    });

    document.getElementById("btn-contraste").addEventListener("click", () => {
        document.body.classList.toggle("alto-contraste");
        // Sincroniza estado com localStorage se desejar manter entre páginas (como na HQ)
        const emContraste = document.body.classList.contains("alto-contraste");
        localStorage.setItem("altoContraste", emContraste);
    });

    // --- 3. BOTAO EXPLORAR (SCROLL SUAVE) ---
    document.getElementById("btn-explorar").addEventListener("click", () => {
        document.getElementById("jornada").scrollIntoView({ behavior: "smooth" });
    });

    // --- 4. CURIOSIDADES ALEATÓRIAS ---
    const curiosidades = [
        "Guarapuava é considerada a capital paranaense da cevada e do malte devido ao seu clima ideal.",
        "A malteação transforma o amido do grão de cevada em açúcares fermentáveis usando apenas água, ar e calor.",
        "A tecnologia de precisão no campo ajuda a economizar até 30% no consumo hídrico das lavouras de cevada.",
        "A integração campo-cidade gera empregos tanto na área agronômica quanto no setor de logística urbana."
    ];

    const txtCuriosidade = document.getElementById("texto-curiosidade");
    document.getElementById("btn-curiosidade").addEventListener("click", () => {
        const indiceAleatorio = Math.floor(Math.random() * curiosidades.length);
        txtCuriosidade.textContent = curiosidades[indiceAleatorio];
    });

    // --- 5. CARROSSEL DE IMAGENS ---
    const slides = document.querySelectorAll(".slide");
    let slideIndex = 0;
    let carrosselIntervalo;

    function mostrarSlide(index) {
        slides.forEach(slide => slide.classList.remove("ativo"));
        if (index >= slides.length) slideIndex = 0;
        if (index < 0) slideIndex = slides.length - 1;
        slides[slideIndex].classList.add("ativo");
    }

    document.querySelector(".carrossel-btn.next").addEventListener("click", () => {
        slideIndex++;
        mostrarSlide(slideIndex);
        reiniciarTemporizador();
    });

    document.querySelector(".carrossel-btn.prev").addEventListener("click", () => {
        slideIndex--;
        mostrarSlide(slideIndex);
        reiniciarTemporizador();
    });

    function iniciarTemporizador() {
        carrosselIntervalo = setInterval(() => {
            slideIndex++;
            mostrarSlide(slideIndex);
        }, 5000); // Muda a cada 5 segundos
    }

    function reiniciarTemporizador() {
        clearInterval(carrosselIntervalo);
        iniciarTemporizador();
    }

    iniciarTemporizador();

    // --- 6. CARDS EXPANSÍVEIS (SUSTENTABILIDADE) ---
    const headersCard = document.querySelectorAll(".card-header");

    headersCard.forEach(header => {
        header.addEventListener("click", () => {
            const cardContent = header.nextElementSibling;
            const isExpanded = header.getAttribute("aria-expanded") === "true";
            
            header.setAttribute("aria-expanded", !isExpanded);
            cardContent.hidden = isExpanded;
            header.querySelector(".icone").textContent = isExpanded ? "+" : "−";
        });
    });

    // --- 7. QUIZ INTERATIVO ---
    const perguntasQuiz = [
        {
            pergunta: "Qual município do Paraná destaca-se imensamente na produção nacional de cevada?",
            alternativas: ["Curitiba", "Guarapuava", "Londrina", "Cascavel"],
            correta: 1
        },
        {
            pergunta: "Qual prática ajuda diretamente no equilíbrio sustentável do campo?",
            alternativas: ["Queimada do solo", "Desperdício hídrico", "Manejo responsável e rotação de culturas", "Desmatamento de encostas"],
            correta: 2
        }
    ];

    const quizContainer = document.getElementById("quiz-container");
    const btnEnviarQuiz = document.getElementById("btn-enviar-quiz");
    const resultadoQuiz = document.getElementById("resultado-quiz");

    function renderizarQuiz() {
        quizContainer.innerHTML = "";
        perguntasQuiz.forEach((item, indexQuestion) => {
            const divQuestao = document.createElement("div");
            divQuestao.classList.add("questao-quiz");

            const pElement = document.createElement("p");
            pElement.innerHTML = `<strong>${indexQuestion + 1}. ${item.pergunta}</strong>`;
            divQuestao.appendChild(pElement);

            const divAlternativas = document.createElement("div");
            divAlternativas.classList.add("alternativas-quiz");

            item.alternativas.forEach((alternativa, indexAlt) => {
                const label = document.createElement("label");
                label.innerHTML = `
                    <input type="radio" name="pergunta${indexQuestion}" value="${indexAlt}">
                    ${alternativa}
                `;
                divAlternativas.appendChild(label);
            });

            divQuestao.appendChild(divAlternativas);
            quizContainer.appendChild(divQuestao);
        });
        btnEnviarQuiz.style.display = "block";
    }

    btnEnviarQuiz.addEventListener("click", () => {
        let pontuacao = 0;
        let validado Completamente = true;

        perguntasQuiz.forEach((item, indexQuestion) => {
            const selecionado = document.querySelector(`input[name="pergunta${indexQuestion}"]:checked`);
            if (!selecionado) {
                validadoCompletamente = false;
            } else {
                if (parseInt(selecionado.value) === item.correta) {
                    pontuacao++;
                }
            }
        });

        if (!validadoCompletamente) {
            resultadoQuiz.textContent = "⚠️ Por favor, responda todas as perguntas do quiz antes de enviar.";
            resultadoQuiz.style.color = "orange";
            return;
        }

        resultadoQuiz.style.color = "var(--cor-texto)";
        if (pontuacao === perguntasQuiz.length) {
            resultadoQuiz.innerHTML = `🌟 Excelente! Você acertou ${pontuacao} de ${perguntasQuiz.length}. Você conhece tudo sobre a jornada sustentável!`;
        } else {
            resultadoQuiz.innerHTML = `👍 Bom esforço! Você acertou ${pontuacao} de ${perguntasQuiz.length}. Continue explorando para aprender mais!`;
        }
    });

    renderizarQuiz();
});
