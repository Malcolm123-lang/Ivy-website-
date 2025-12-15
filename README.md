<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Hey Ivy 👋🫂</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 40px;
            background: #ffccd5; /* soft pink theme */
            color: #800020; /* dark red text */
        }
        button {
            margin: 10px;
            padding: 15px 25px;
            font-size: 16px;
            border-radius: 5px;
            border: none;
            background: #ff4d6d;
            color: white;
            cursor: pointer;
        }
        #options-yes, #noPage, #reminderPage {
            display: none;
        }
        img {
            max-width: 200px;
            margin: 10px;
            border-radius: 10px;
        }
        #slideshow img {
            max-width: 300px;
            border-radius: 10px;
            margin-top: 20px;
            opacity: 0;
            transition: opacity 0.8s;
        }
        #slideshow img.show {
            opacity: 1;
        }
        #slideshow p {
            font-size: 18px;
            margin-top: 10px;
            opacity: 0;
            transition: opacity 0.8s;
        }
        #slideshow p.show {
            opacity: 1;
        }
        #timeLeft {
            font-weight: bold;
            margin-top: 5px;
        }
    </style>
</head>
<body>

<h1>Hey Ivy 👋🫂</h1>
<h2>Do you feel down 😔?</h2>

<!-- Initial Yes/No options -->
<div id="options-no">
    <button onclick="showMessageNo()">No</button>
    <button onclick="showOptionsYes()">Yes</button>
</div>

<!-- Yes options -->
<div id="options-yes">
    <button onclick="callIvy()">You can always call me 😉 🤙</button>
    <button onclick="textIvy()">You can always text me 😁</button>
    <button onclick="showReminder()">Reminder</button>
</div>

<!-- No Page with her image + audio -->
<div id="noPage">
    <h2>If you ever feel down 😔</h2>
    <p>Just know I love you 👠♀️🫂 and you're one of the most amazing women I know ❤️</p>
    <div>
        <img src="ivy2.png" alt="Ivy smiling">
    </div>
    <button onclick="playAudio()">If you still feel down, hear me ❤️</button>
</div>

<!-- Audio -->
<audio id="assuranceAudio">
    <source src="assurance.mp3" type="audio/mpeg">
</audio>

<!-- Reminder Slideshow -->
<div id="reminderPage">
    <h2>Of the many reasons you're my friend 🫂</h2>
    <button id="startBtn" onclick="startSlideshow()">Start</button>
    
    <div id="slideshow">
        <img id="slideImage" src="" alt="">
        <p id="slideText"></p>
        <p id="timeLeft"></p>
    </div>
    <button id="endBtn" onclick="endSlideshow()" style="display:none;">End</button>
</div>

<script>
let slideTimer;

// Show No page
function showMessageNo() {
    document.getElementById('noPage').style.display = 'block';
    document.getElementById('options-no').style.display = 'none';
}

// Show Yes options
function showOptionsYes() {
    document.getElementById('options-yes').style.display = 'block';
    document.getElementById('options-no').style.display = 'none';
}

// Call button
function callIvy() {
    window.location.href = "tel:0799662800";
}

// Text button
function textIvy() {
    window.location.href = "sms:0799662800";
}

// Play audio button
function playAudio() {
    var audio = document.getElementById("assuranceAudio");
    audio.play();
}

// Show Reminder page
function showReminder() {
    document.getElementById('options-yes').style.display = 'none';
    document.getElementById('reminderPage').style.display = 'block';
}

// Reminder slideshow data
const reasons = [
    { img: 'ivy1.jpg', text: "You're the most beautiful woman I know, and your beauty is both inside and out 🫠🥰." },
    { img: 'ivy5.jpg', text: "Your vibe and personality are intoxicatingly amazing and unique 🥳🤩." },
    { img: 'ivy3.jpg', text: "You respect yourself and others and only resort to violence when necessary 🫡." },
    { img: 'ivy4.jpg', text: "You've achieved so far you rarely notice it, and you're precious in ways you may not even fathom 🥹🥰." }
];

function startSlideshow() {
    document.getElementById('startBtn').style.display = 'none';
    document.getElementById('endBtn').style.display = 'inline-block';

    let i = 0;
    const imgElem = document.getElementById('slideImage');
    const textElem = document.getElementById('slideText');
    const timeElem = document.getElementById('timeLeft');

    function nextSlide() {
        if (i >= reasons.length) {
            endSlideshow();
            return;
        }

        imgElem.classList.remove('show');
        textElem.classList.remove('show');

        setTimeout(() => {
            imgElem.src = reasons[i].img;
            textElem.textContent = reasons[i].text;

            imgElem.classList.add('show');
            textElem.classList.add('show');

            let seconds = 4;
            timeElem.textContent = `Time left: ${seconds}s`;

            slideTimer = setInterval(() => {
                seconds--;
                timeElem.textContent = `Time left: ${seconds}s`;
                if (seconds <= 0) clearInterval(slideTimer);
            }, 1000);

            setTimeout(() => {
                clearInterval(slideTimer);
                i++;
                nextSlide();
            }, 4000);
        }, 800);
    }

    nextSlide();
}

function endSlideshow() {
    clearInterval(slideTimer);
    document.getElementById('reminderPage').style.display = 'none';
    document.getElementById('options-yes').style.display = 'block';
    document.getElementById('startBtn').style.display = 'inline-block';
    document.getElementById('endBtn').style.display = 'none';
}
</script>

</body>
</html>
