# Los-hijosdebto
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Quiz de Inteligencia Emocional</title>
<style>
body {
    font-family: Arial, sans-serif;
    background-color: #f4f4f9;
    text-align: center;
    padding: 20px;
}
.quiz-container {
    background: white;
    padding: 20px;
    border-radius: 10px;
    max-width: 500px;
    margin: auto;
    box-shadow: 0 0 10px rgba(0,0,0,0.1);
}
button {
    display: block;
    margin: 10px auto;
    padding: 10px;
    width: 80%;
    border: none;
    border-radius: 5px;
    cursor: pointer;
    background-color: #6c63ff;
    color: white;
}
button:hover {
    background-color: #4e47cc;
}
#timer {
    font-weight: bold;
    color: red;
}
.result {
    font-size: 18px;
    font-weight: bold;
}
</style>
</head>
<body>

<div class="quiz-container">
    <h2>Quiz de Inteligencia Emocional</h2>
    <p id="timer">Tiempo: 15</p>
    <p id="question"></p>
    <div id="answers"></div>
    <p id="feedback"></p>
    <p class="result" id="result"></p>
    <button onclick="restartQuiz()" id="restartBtn" style="display:none;">Reiniciar</button>
</div>

<script>
const questions = [
{
    question: "Tu amigo está llorando porque perdió su mascota. ¿Qué haces?",
    answers: ["Lo ignoro", "Me burlo", "Lo escucho y lo consuelo", "Le digo que no es importante"],
    correct: 2,
    explanation: "Escuchar y consolar demuestra empatía."
},
{
    question: "Te sientes muy enojado en clase. ¿Qué haces?",
    answers: ["Grito", "Respiro profundo y me calmo", "Golpeo la mesa", "Salgo corriendo"],
    correct: 1,
    explanation: "Respirar ayuda a regular la emoción."
},
{
    question: "Un compañero se equivoca en público. ¿Qué haces?",
    answers: ["Me río", "Lo critico", "Lo apoyo", "Lo ignoro"],
    correct: 2,
    explanation: "Apoyar fortalece la empatía y el respeto."
},
{
    question: "Tienes un problema con un amigo. ¿Qué haces?",
    answers: ["Dejo de hablarle", "Hablar y buscar solución", "Publico algo negativo", "Me enojo más"],
    correct: 1,
    explanation: "Hablar y buscar soluciones demuestra madurez emocional."
}
];

let currentQuestion = 0;
let score = 0;
let timeLeft = 15;
let timer;

function startTimer() {
    timeLeft = 15;
    document.getElementById("timer").textContent = "Tiempo: " + timeLeft;
    timer = setInterval(() => {
        timeLeft--;
        document.getElementById("timer").textContent = "Tiempo: " + timeLeft;
        if (timeLeft === 0) {
            clearInterval(timer);
            nextQuestion();
        }
    }, 1000);
}

function showQuestion() {
    const q = questions[currentQuestion];
    document.getElementById("question").textContent = q.question;
    const answersDiv = document.getElementById("answers");
    answersDiv.innerHTML = "";
    document.getElementById("feedback").textContent = "";

    q.answers.forEach((answer, index) => {
        const button = document.createElement("button");
        button.textContent = answer;
        button.onclick = () => checkAnswer(index);
        answersDiv.appendChild(button);
    });

    startTimer();
}

function checkAnswer(index) {
    clearInterval(timer);
    const q = questions[currentQuestion];
    if (index === q.correct) {
        score++;
        document.getElementById("feedback").textContent = "✔️ Correcto. " + q.explanation;
    } else {
        document.getElementById("feedback").textContent = "❌ Incorrecto. " + q.explanation;
    }
    setTimeout(nextQuestion, 2000);
}

function nextQuestion() {
    currentQuestion++;
    if (currentQuestion < questions.length) {
        showQuestion();
    } else {
        showResult();
    }
}

function showResult() {
    let message = "";
    if (score === 4) {
        message = "🟢 Alta inteligencia emocional";
    } else if (score >= 2) {
        message = "🟡 Buen manejo emocional, pero puedes mejorar";
    } else {
        message = "🔴 Necesitas trabajar más en tus emociones";
    }

    document.getElementById("question").textContent = "Juego terminado";
    document.getElementById("answers").innerHTML = "";
    document.getElementById("feedback").textContent = "";
    document.getElementById("timer").textContent = "";
    document.getElementById("result").textContent = "Tu puntaje: " + score + "/4 - " + message;
    document.getElementById("restartBtn").style.display = "block";
}

function restartQuiz() {
    currentQuestion = 0;
    score = 0;
    document.getElementById("result").textContent = "";
    document.getElementById("restartBtn").style.display = "none";
    showQuestion();
}

showQuestion();
</script>

</body>
</html>
