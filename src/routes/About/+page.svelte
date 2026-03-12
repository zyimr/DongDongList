<script>
    import Home from './+page.svelte'
    import Contact from '../Contact/+page.svelte'
    import history from '../History/+page.svelte'
    import Schedule from '../Schedule/+page.svelte'
    import About from './+page.svelte'
</script>
<body></body>

<!-- header-->

<h1 class = "header"> DongDongList </h1>
<div class = "navbar">

</div>
<div class="nav-container">
    <ul class="nav-list">
        <li><a href="/src/routes/+page.svelte">Home</a></li>
        <li><a href="/src/routes/Schedule/+page.svelte">Schedule</a></li>
        <li><a href="/src/routes/History/+page.svelte">History</a></li>
        <li><a href="/src/routes/Contact/+page.svelte">Contact</a></li>
        <li><a href="/src/routes/About/+page.svelte">About</a></li>
    </ul>
    <div class="wave-container">
        <h3 class = "wave-welcome"> <span>W</span><span>e</span><span>l</span><span>c</span><span>o</span><span>m</span><span>e</span> <span>to</span> 
        <span>D</span><span>o</span><span>n</span><span>g</span><span>D</span><span>o</span><span>n</span><span>g</span><span>L</span><span>i</span><span>s</span><span>t</span></h3>
    </div>
</div>

<!-- content -->

<div class="about-container">
    <h1>About DongDongList</h1>
    <div> 
        <p>DongDongList adalah platform digital yang didedikasikan
            untuk menyediakan akses mudah dan terorganisir terhadap berbagai judul
            anime jepang dan donghua animasi Tiongkok. Kami hadir sebagai solusi 
            bagi para penggemar animasi asia yang menginginkan pengalaman menonton
            yang nyaman , praktis,dan terpusat dalam  satu website.
            Nama  DongDongList merupakan kombinasi dari kata Donghua dan List 
            , yang mencerminkan komitmen kami untuk menyajikan daftar tontonan terbaik 
            dalam satu platform yang terstruktur dan mudah di akses.
        </p>

        <h2> Fokus dan Konten</h2>
        <p> DongDongList menyediakan berbagai genre ,mulai dari aksi,
            petualangan,fantasi,romantis, hingga cultivation dan isekai.
            Beberapa judul donghua populer yang banyak diminati penonton 
            antara lain :
        </p>
            <ul> 
                <li> Battle Through the Heavens</li>
                <li>Soul Land </li>
                <li>Perfect world</li>
                <li>Renegade immortal</li>
                <li>dan lain-lain</li>
            </ul>
        <p> Kami berupaya untuk terus memperbarui infromasi dan daftar
            donghua secara berkala guna memastikan pengguna mendapatkan 
            akses terhadap konten terbaru dan yang sedang tayang (ongoing).
        </p>
        <h2> Komitmen Kami</h2>
        <p> DongDongList berkomitmen untuk:</p>
        <ul>
            <li>Menyediakan antarmuka yang modern,responsif, dan ramah pengguna.</li>
            <li>Memudahkan pencarian dan pengelompokan konten berdasarkan genre maupun status tayang.</li>
            <li>Memberikan pengalamann akses yang stabil melalui perangkat maupun mobile.</li>
            <li>Mengembangkan platform yang informatif dan relevan bagi pecinta anime dan donghua.</li>
        </ul>
        <h2> Visi</h2>
        <p> Menjadi platform referensi utama bagi penikmat anime dan donghua di
            indonesia maupun secara global dengan menghadirkan pengalaman pengguna 
            yang optimal, terstruktur, dan terpercaya.
        </p>

    </div>
</div>
<!-- footer -->
<footer>
    <p>Copyright ©️ 2026 DongDongList. All rights reserved.</p>
</footer>
<style>
    body {
        background-color: rgb(8, 152, 155);
        padding: 0;
        margin: 0;
        background-position: center;
    }

    .header {
        background-color: rgb(5, 208, 201);
        background-image: url('/imagebackground/headerimage2.png');
        background-position: center;
        background-size: cover;
        border-radius: 20px;
        height: 180px;
        width: 100%;
        display:flex;
        color:transparent;
        align-items: center;
        justify-content: center;
        padding: -10px;
        margin: 0px;
    }

    .wave-welcome {
        color: white;
        text-shadow: 2px 2px 4px aqua;
        animation-delay: 2s;
        animation-name: wave;
        animation-duration: 2s;
        animation-iteration-count: infinite;
    }

    .wave-welcome span {
        animation-timing-function: ease-in-out;
        display: inline-block;
        animation: wave 2s ease-in-out infinite;
    }

    .wave-welcome span:nth-child(1) { animation-delay: 0s;}
    .wave-welcome span:nth-child(2) { animation-delay: 0.1s;}
    .wave-welcome span:nth-child(3) { animation-delay: 0.2s;}
    .wave-welcome span:nth-child(4) { animation-delay: 0.3s;}
    .wave-welcome span:nth-child(5) { animation-delay: 0.4s;}
    .wave-welcome span:nth-child(6) { animation-delay: 0.5s;}
    .wave-welcome span:nth-child(7) { animation-delay: 0.6s;}
    .wave-welcome span:nth-child(8) { animation-delay: 0.7s;}
    .wave-welcome span:nth-child(9) { animation-delay: 0.8s;}
    .wave-welcome span:nth-child(10) { animation-delay: 0.9s;}
    .wave-welcome span:nth-child(11) { animation-delay: 1.0s;}
    .wave-welcome span:nth-child(12) { animation-delay: 1.1s;}
    .wave-welcome span:nth-child(13) { animation-delay: 1.2s;}
    .wave-welcome span:nth-child(14) { animation-delay: 1.3s;}
    .wave-welcome span:nth-child(15) { animation-delay: 1.4s;}
    .wave-welcome span:nth-child(16) { animation-delay: 1.5s;}
    .wave-welcome span:nth-child(17) { animation-delay: 1.6s;}
    .wave-welcome span:nth-child(18) { animation-delay: 1.7s;}
    .wave-welcome span:nth-child(19) { animation-delay: 1.8s;}
    .wave-welcome span:nth-child(20) { animation-delay: 1.9s;}

    @keyframes wave {
    0%{transform: translateY(0);}
    50% {transform: translateY(-5px);}
    100% {transform: translateY(0);}
    }


    .nav-list {
        color: white;
        list-style-type: none;
        display: flex;
        gap: 30px;
        text-align: center;
        width: 80%;
        justify-content: center;
        transition: 0.5s;
    }

    .nav-list li:hover {
        transition-delay: 0.2s;
        color: blue;
        background-color: aqua;
        border-radius: 5px;
        text-decoration: none;
    }

    .nav-list a {
        text-decoration: none;
        color: inherit;
    }
    .about-container {
        background-color: rgb(5, 208, 201);
        width: auto;
        height: auto;
        border-radius: 20px;
        text-align: center;
    }
    footer {
        color: rgb(252, 251, 251);
        text-align: center;
        padding: 10px;
        margin-top: 20px;
    }
</style>