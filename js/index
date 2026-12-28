document.addEventListener("DOMContentLoaded", () => {
    const mobileTrigger = document.getElementById("mobile-trigger");
    const mobileMenu = document.getElementById("mobile-menu");

    if (mobileTrigger && mobileMenu) {
        mobileTrigger.addEventListener("click", () => {
            mobileMenu.classList.toggle("open");
        });
        mobileMenu.querySelectorAll("a").forEach((link) => {
            link.addEventListener("click", () => mobileMenu.classList.remove("open"));
        });
    }

    const nowInit = new Date();
    const nextYear = nowInit.getFullYear() + 1;
    const targetDate = new Date(nextYear, 0, 1, 0, 0, 0);

    const targetYearTitle = document.getElementById("target-year-title");
    if (targetYearTitle) {
        targetYearTitle.textContent = `встречаем ${nextYear} год`;
    }

    const pad = (n) => String(n).padStart(2, "0");

    function updateTimer() {
        const now = new Date();
        const diff = targetDate - now;

        if (diff <= 0) {
            document.getElementById("t-days").textContent = "00";
            document.getElementById("t-hours").textContent = "00";
            document.getElementById("t-minutes").textContent = "00";
            document.getElementById("t-seconds").textContent = "00";
            document.getElementById("live-status-text").textContent = "С Новым годом!";
            return;
        }

        const days = Math.floor(diff / (1000 * 60 * 60 * 24));
        const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
        const minutes = Math.floor((diff / (1000 * 60)) % 60);
        const seconds = Math.floor((diff / 1000) % 60);

        document.getElementById("t-days").textContent = pad(days);
        document.getElementById("t-hours").textContent = pad(hours);
        document.getElementById("t-minutes").textContent = pad(minutes);
        document.getElementById("t-seconds").textContent = pad(seconds);
    }

    updateTimer();
    setInterval(updateTimer, 1000);

    const garlandStrip = document.getElementById("garland-strip");
    const treeBulbs = document.querySelectorAll("#tree-lights .bulb");
    const garlandModeBadge = document.getElementById("garland-mode-badge");

    const garlandModes = [
        { name: "Классика", colors: ["#ef4444", "#fbbf24", "#22c55e", "#3b82f6"] },
        { name: "Ледяной", colors: ["#e0f2fe", "#38bdf8", "#22d3ee", "#818cf8"] },
        { name: "Золотой", colors: ["#fef08a", "#fbbf24", "#f59e0b", "#fb923c"] },
        { name: "Неон", colors: ["#f472b6", "#c084fc", "#22d3ee", "#4ade80"] },
    ];
    let currentGarlandMode = 0;

    // Создаём лампочки сверху
    const bulbCount = 18;
    for (let i = 0; i < bulbCount; i++) {
        const bulb = document.createElement("span");
        bulb.className = "garland-bulb";
        bulb.style.animationDelay = `${(i % 5) * 0.25}s`;
        garlandStrip.appendChild(bulb);
    }

    function applyGarlandMode() {
        const mode = garlandModes[currentGarlandMode];
        garlandModeBadge.textContent = `Режим: ${mode.name}`;

        document.querySelectorAll(".garland-bulb").forEach((el, idx) => {
            const color = mode.colors[idx % mode.colors.length];
            el.style.backgroundColor = color;
            el.style.boxShadow = `0 0 12px ${color}`;
        });

        treeBulbs.forEach((bulb, idx) => {
            bulb.setAttribute("fill", mode.colors[idx % mode.colors.length]);
        });
    }

    applyGarlandMode();

    function nextGarlandMode() {
        currentGarlandMode = (currentGarlandMode + 1) % garlandModes.length;
        applyGarlandMode();
    }

    document.getElementById("btn-garland").addEventListener("click", nextGarlandMode);
    document.getElementById("interactive-tree").addEventListener("click", (e) => {
        e.stopPropagation();
        nextGarlandMode();
    });

    // 4. Авто-анимация №1 (снегопад на Canvas) + Интерактив №2 (салют)
    const canvas = document.getElementById("snow-canvas");
    const ctx = canvas.getContext("2d");
    let width = (canvas.width = window.innerWidth);
    let height = (canvas.height = window.innerHeight);

    window.addEventListener("resize", () => {
        width = canvas.width = window.innerWidth;
        height = canvas.height = window.innerHeight;
    });

    const snowflakes = Array.from({ length: 85 }, () => ({
        x: Math.random() * width,
        y: Math.random() * height,
        r: Math.random() * 2.8 + 1,
        vy: Math.random() * 1.1 + 0.45,
        vx: (Math.random() - 0.5) * 0.6,
        alpha: Math.random() * 0.55 + 0.35,
    }));

    const sparks = [];

    function launchFirework(x = Math.random() * width * 0.8 + width * 0.1, y = Math.random() * height * 0.38 + height * 0.12) {
        const palette = ["#fbbf24", "#22d3ee", "#f472b6", "#4ade80", "#ffffff"];
        const color = palette[Math.floor(Math.random() * palette.length)];
        const count = 42;

        for (let i = 0; i < count; i++) {
            const angle = (Math.PI * 2 * i) / count;
            const speed = Math.random() * 3.8 + 1.4;
            sparks.push({
                x,
                y,
                vx: Math.cos(angle) * speed,
                vy: Math.sin(angle) * speed,
                life: 1,
                color,
            });
        }
    }

    document.getElementById("btn-fireworks").addEventListener("click", () => {
        launchFirework();
        setTimeout(() => launchFirework(), 180);
    });

    document.getElementById("sky-stage").addEventListener("click", (e) => {
        launchFirework(e.clientX, e.clientY);
    });

    function animateCanvas() {
        ctx.clearRect(0, 0, width, height);

        // Снег
        for (const f of snowflakes) {
            f.y += f.vy;
            f.x += f.vx;
            if (f.y > height) {
                f.y = -6;
                f.x = Math.random() * width;
            }
            if (f.x > width) f.x = 0;
            if (f.x < 0) f.x = width;

            ctx.beginPath();
            ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
            ctx.fillStyle = `rgba(241, 245, 249, ${f.alpha})`;
            ctx.fill();
        }

        // Салют
        for (let i = sparks.length - 1; i >= 0; i--) {
            const s = sparks[i];
            s.x += s.vx;
            s.y += s.vy;
            s.vy += 0.04;
            s.life -= 0.018;

            if (s.life <= 0) {
                sparks.splice(i, 1);
                continue;
            }

            ctx.beginPath();
            ctx.arc(s.x, s.y, 2.4, 0, Math.PI * 2);
            ctx.fillStyle = s.color;
            ctx.globalAlpha = s.life;
            ctx.fill();
            ctx.globalAlpha = 1;
        }

        requestAnimationFrame(animateCanvas);
    }
    animateCanvas();

    const predictions = [
        "В новом году вас ждёт неожиданная и очень приятная встреча.",
        "Один из ваших давних проектов выстрелит и принесёт отличный результат.",
        "Путешествие, о котором вы думали, станет ближе, чем кажется.",
        "Удача будет на вашей стороне в новом важном начинании.",
        "Этот год подарит много спокойных вечеров и уютных моментов.",
        "Вас ждёт прорыв в учёбе, работе или творчестве.",
        "Хорошие новости придут в самый неожиданный момент.",
        "Смелое решение в начале года откроет отличные перспективы.",
    ];
    let giftCount = 0;

    function openGift() {
        const text = predictions[Math.floor(Math.random() * predictions.length)];
        giftCount += 1;
        document.getElementById("gift-result").textContent = text;
        document.getElementById("gift-counter").textContent = `Открыто: ${giftCount}`;
        launchFirework();
    }

    document.getElementById("btn-gift").addEventListener("click", () => {
        openGift();
        document.getElementById("interactives").scrollIntoView({ behavior: "smooth" });
    });
    document.getElementById("btn-gift-alt").addEventListener("click", openGift);

    const bgMusic = new Audio("audio/1.mp3");
    bgMusic.loop = true; // Чтобы музыка играла по кругу
    bgMusic.volume = 0.5; // Громкость от 0.0 до 1.0

    let isPlaying = false;
    const btnMusic = document.getElementById("btn-music");

    btnMusic.addEventListener("click", () => {
        if (isPlaying) {
            bgMusic.pause();
            isPlaying = false;
            btnMusic.textContent = "4. Мелодия: Выкл";
        } else {
            bgMusic.play()
                .then(() => {
                    isPlaying = true;
                    btnMusic.textContent = "4. Мелодия: Вкл";
                })
                .catch((err) => {
                    console.error("Ошибка воспроизведения:", err);
                });
        }
    });


    document.getElementById("btn-personalize").addEventListener("click", () => {
        document.getElementById("personalize-panel").scrollIntoView({ behavior: "smooth" });
        document.getElementById("input-name").focus();
    });

    document.getElementById("personalize-form").addEventListener("submit", (e) => {
        e.preventDefault();
        const nameVal = document.getElementById("input-name").value.trim();
        const wishVal = document.getElementById("input-wish").value.trim();

        if (nameVal) {
            document.getElementById("greeting-title").textContent = nameVal;
        }
        if (wishVal) {
            document.getElementById("greeting-body").textContent = wishVal;
        }
        document.getElementById("copy-status").textContent = "Открытка обновлена!";
        document.getElementById("hero").scrollIntoView({ behavior: "smooth" });
    });

    document.getElementById("btn-copy-wish").addEventListener("click", () => {
        const title = document.getElementById("greeting-title").textContent;
        const body = document.getElementById("greeting-body").textContent;
        const fullText = `${title}\n${body}`;

        if (navigator.clipboard && navigator.clipboard.writeText) {
            navigator.clipboard.writeText(fullText).then(() => {
                document.getElementById("copy-status").textContent = "Текст скопирован в буфер обмена!";
            });
        } else {
            document.getElementById("copy-status").textContent = "Скопируйте текст вручную из карточки.";
        }
    });
});
