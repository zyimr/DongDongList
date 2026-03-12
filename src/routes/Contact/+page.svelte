<script>
    import Home from '../+page.svelte'
    import About from '../About/+page.svelte'
    import History from '../History/+page.svelte'
    import Schedule from '../Schedule/+page.svelte'

    
</script>
<body></body>

<!-- header -->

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

<div class="contact-container">
    <h1>Contact Information</h1>
    <h2>Hubungi kami</h2>
    <p>Kami di DongDongList selalu terbuka terhadap pertanyaan,
        masukan, maupun, kerja sama dari para pengguna dan komunitas 
        pecinta anime serta donghua. Jika anda memiliki pertanyaan terkait 
        layanan,saran pengembangan, atau ingin melaporkan suatu kendala 
        pada website, silahkan hubungi kami melalui informasi kontak berikut.
    </p>


    <h2>Informasi Kontak</h2>
    <div class = "contact-info"> 
        <h3 class = "contact-item">Email: <a href="mailto:dongdonglist@gmail.com">dongdonglist@gmail.com</a></h3>
        <h3 class = "contact-item">Phone: +623151715577 </h3>
    </div>


    <h2>Jam Operasional</h2>
    <p>Senin - jumat</p>
    <p>09.00 - 17.00</p>

    <p>Kami menghargai setiap masukan yang di berikan 
        oleh pengguna karena hal tersebut membantu kami 
        terus meningkatkan kualitas layanan DongDongList.
    </p>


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
    }

    .nav-list a {
        text-decoration: none;
        color: inherit;
    }
    .contact-container {
        background-color: rgb(5, 208, 201);
        width: 100%;
        height:  100%;
        text-align: center;
        border-radius: 20px;
    }
    footer {
        color: rgb(252, 251, 251);
        text-align: center;
        padding: 10px;
        margin-top: 20px;
    }
    .contact-item {
        margin: 10px 0;
        text-decoration: none;
    }
</style>