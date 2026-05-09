<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thansinee | Cosmic Portfolio</title>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Prompt:wght@300;600&display=swap" rel="stylesheet">
    <style>
        :root {
            --primary-glow: #00f2ff;
            --secondary-glow: #0062ff;
            --accent-color: #ff00e5;
            --bg-dark: #050505;
        }

        body {
            margin: 0;
            padding: 0;
            font-family: 'Prompt', sans-serif;
            background: var(--bg-dark);
            color: white;
            overflow-x: hidden;
        }

        /* พื้นหลังอวกาศแบบ Dynamic */
        .stars-bg {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at center, #1b2735 0%, #090a0f 100%);
            z-index: -1;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            padding: 50px 20px;
        }

        /* Header สุดว้าว */
        header {
            text-align: center;
            padding: 100px 0;
            position: relative;
        }

        h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 4rem;
            margin: 0;
            background: linear-gradient(to right, var(--primary-glow), var(--accent-color));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            text-shadow: 0 0 30px rgba(0, 242, 255, 0.5);
        }

        .student-id {
            font-family: 'Orbitron', sans-serif;
            letter-spacing: 5px;
            color: var(--primary-glow);
            opacity: 0.8;
        }

        /* Card ดีไซน์ล้ำๆ */
        .glass-card {
            background: rgba(255, 255, 255, 0.05);
            backdrop-filter: blur(15px);
            border: 1px solid rgba(255, 255, 255, 0.1);
            border-radius: 20px;
            padding: 40px;
            margin: 30px 0;
            transition: 0.4s;
        }

        .glass-card:hover {
            transform: translateY(-10px);
            border-color: var(--primary-glow);
            box-shadow: 0 0 40px rgba(0, 242, 255, 0.2);
        }

        h2 {
            font-family: 'Orbitron', sans-serif;
            color: var(--accent-color);
            border-left: 5px solid var(--accent-color);
            padding-left: 15px;
        }

        /* Skill Bar */
        .skill-container {
            margin-top: 20px;
        }

        .skill-bar {
            background: rgba(255, 255, 255, 0.1);
            height: 10px;
            border-radius: 5px;
            margin-bottom: 20px;
        }

        .skill-per {
            height: 100%;
            background: linear-gradient(90deg, var(--primary-glow), var(--secondary-glow));
            border-radius: 5px;
            position: relative;
        }

        /* Animation */
        @keyframes pulse {
            0% { opacity: 0.5; }
            50% { opacity: 1; }
            100% { opacity: 0.5; }
        }

        .status-dot {
            display: inline-block;
            width: 10px;
            height: 10px;
            background: #00ff00;
            border-radius: 50%;
            margin-right: 10px;
            box-shadow: 0 0 10px #00ff00;
            animation: pulse 2s infinite;
        }
    </style>
</head>
<body>

<div class="stars-bg"></div>

<div class="container">
    <header>
        <p class="student-id">SYSTEM IDENTIFIED: 6757100061</p>
        <h1>THANSINEE SAMDAENGDET</h1>
        <p style="font-size: 1.2rem; opacity: 0.7;">Multiverse Architect & Reality Developer</p>
    </header>

    <section class="glass-card">
        <h2><span class="status-dot"></span>EDUCATION (ข้ามมิติ)</h2>
        <p><strong>UA Academy (High-End Division)</strong> - สาขาการจัดการพลังงานคอสมิก</p>
        <p style="color: #aaa;">"จบการศึกษาด้วยคะแนนสูงสุดในประวัติศาสตร์สถาบัน พร้อมใบประกาศเกียรติคุณจากออลไมท์"</p>
        <hr style="opacity: 0.1;">
        <p><strong>Hogwarts School of Witchcraft and Wizardry</strong> - วิชาการพัฒนาซอฟต์แวร์ด้วยเวทมนตร์คาถา</p>
    </section>

    <section class="glass-card">
        <h2>MY SUPER POWERS</h2>
        <div class="skill-container">
            <p>Reality Manipulation (UI/UX)</p>
            <div class="skill-bar"><div class="skill-per" style="width: 95%;"></div></div>
            
            <p>Interstellar Coding (React / Node.js)</p>
            <div class="skill-bar"><div class="skill-per" style="width: 88%;"></div></div>

            <p>Time Stone Management (Deadline Warrior)</p>
            <div class="skill-bar
