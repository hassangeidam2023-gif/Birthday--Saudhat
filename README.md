# Birthday--Saudhat
I birthday present for my girlfriend 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Saudhat ❤️</title>

<style>
body {
    margin: 0;
    background: black;
    overflow: hidden;
    font-family: Arial, sans-serif;
    color: white;
    text-align: center;
}


<audio id="music" loop>
    <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3">
</audio>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

canvas.width = window.innerWidth;
canvas.height = window.innerHeight;

let growth = 0;
let finished = false;

// 🌱 Tree growth
function drawTree() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    ctx.strokeStyle = "#ff4d6d";
    ctx.lineWidth = 4;

    ctx.beginPath();
    ctx.moveTo(canvas.width/2, canvas.height);
    ctx.lineTo(canvas.width/2, canvas.height - growth);
    ctx.stroke();

    if (growth > 200) {
        drawHeart(canvas.width/2, canvas.height - 200);
    }

    growth += 2;

    if (growth < 220) {
        requestAnimationFrame(drawTree);
    } else {
        showMessages();
        setTimeout(startFireworks, 5000);
    }
}

// ❤️ Heart with name
function drawHeart(x, y) {
    for (let i = 0; i < 200; i++) {
        let t = Math.random() * Math.PI * 2;
        let r = 10 * Math.sqrt(Math.random());

        let px = x + r * 16 * Math.pow(Math.sin(t), 3);
        let py = y - r * (
            13 * Math.cos(t)
            - 5 * Math.cos(2*t)
            - 2 * Math.cos(3*t)
            - Math.cos(4*t)
        );

        ctx.fillStyle = `hsl(${Math.random()*360}, 100%, 70%)`;
        ctx.fillRect(px, py, 3, 3);
    }

    // Name in center
    ctx.fillStyle = "white";
    ctx.font = "bold 28px Arial";
    ctx.textAlign = "center";
    ctx.fillText("SAUDHAT ❤️", x, y);
}

// 💌 Messages
function showMessages() {
    const lines = [
        "Hey you 💕",
        "Happy Birthday 🎂",
        "May God bless you 🙏",
        "And give you happiness 💖",
        "You mean a lot to me 💫",
        "I love you ❤️"
    ];

    const msgDiv = document.getElementById("msg");

    lines.forEach((text, index) => {
        setTimeout(() => {
            let line = document.createElement("div");
            line.className = "line";
            line.textContent = text;
            msgDiv.appendChild(line);
        }, index * 1000);
    });
}

// 🎆 Fireworks
function startFireworks() {
    for (let i = 0; i < 10; i++) {
        setTimeout(() => {
            let x = Math.random() * canvas.width;
            let y = Math.random() * canvas.height / 2;
            createExplosion(x, y);
        }, i * 500);
    }
}

function createExplosion(x, y) {
    for (let i = 0; i < 50; i++) {
        let angle = Math.random() * 2 * Math.PI;
        let speed = Math.random() * 4;

        let px = x;
        let py = y;

        let dx = Math.cos(angle) * speed;
        let dy = Math.sin(angle) * speed;

        let life = 30;

        function animate() {
            if (life-- <= 0) return;

            ctx.fillStyle = `hsl(${Math.random()*360},100%,60%)`;
            ctx.fillRect(px, py, 3, 3);

            px += dx;
            py += dy;

            requestAnimationFrame(animate);
        }

        animate();
    }
}

// ▶️ Tap to start
document.getElementById("startScreen").onclick = () => {
    document.getElementById("startScreen").style.display = "none";
    document.getElementById("music").play();
    drawTree();
};
</script>

</body>
</html>
