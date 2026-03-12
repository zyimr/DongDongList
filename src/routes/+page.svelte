<script>
    import About from './About/+page.svelte'
    import Contact from './Contact/+page.svelte'
    import Schedule from './Schedule/+page.svelte'
    import History from './History/+page.svelte'
</script>

<!-- Header -->
<body></body>
<h1 class = "header">DongDongList</h1>
<div class = "navbar">
</div>
<div class="nav-container">
    <ul class="nav-list">
        <li><a href="/">Home</a></li>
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
<input class="search" type="search" name="cari donghua">
<button type="button"> 🔎</button>

<!-- Content -->

<div class = "content-container">
<div class = "box btth"><img src = "/imagecontent/btth.jpg" width = "100px" height = "150px" alt = "btth"><a href="https://anichin.cafe/battle-through-the-heavens-season-5-episode-189-subtitle-indonesia/">Battle Through the Heavens</a></div>
<div class = "box"><img src = "/imagecontent/talesofherdinggods.jpg" width = "100px" height = "150px" alt = "tohg">Tales of Herding Gods</div>
<div class = "box"><img src = "/imagecontent/azurelegacy.jpg" width = "100px" height = "150px" alt = "azl">Azure Legacy</div>
<div class = "box"><img src = "/imagecontent/renegadeimmortal.jpg" width = "100px" height = "150px" alt = "rgil">Renegade Immortal</div>
<div class = "box"><img src = "/imagecontent/perfectworld.jpg" width = "100px" height = "150px" alt = "pw">Perfect World</div>
<div class = "box"><img src = "/imagecontent/soulland.jpeg" width = "100px" height = "150px" alt = "sl">Soul Land</div>
<div class = "box"><img src = "/imagecontent/tos.jpg" width = "100px" height = "150px" alt = "tos">Throne of Seal</div>
<div class = "box"><img src = "/imagecontent/stlrtn.jpg" width = "100px" height = "150px" alt = "stellar">Stellar Transformation</div>
<div class = "box"><img src = "/imagecontent/100y.jpg" width = "100px" height = "150px" alt = "100years">100.000 Years of Refining Qi</div>
<div class = "box"><img src = "/imagecontent/againsthegods.jpg" width = "100px" height = "150px" alt = "againsthegods">Againts the Gods</div>
<div class = "box"><img src = "/imagecontent/apotheosis.jpg" width = "100px" height = "150px" alt = "apotheosis">Apotheosis</div>
<div class = "box"><img src = "/imagecontent/arecordofamortalsjourneytoimmortality.jpeg" width = "100px" height = "150px" alt = "A Record of A Mortal's Journey to Immortality">A Record of A Mortal's Journey to Immortality</div>
<div class = "box"><img src = "/imagecontent/dubuxiaoyao.jpg" width = "100px" height = "150px" alt = "Dubu Xiaoyao">Dubu Xiaoyao</div>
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
        padding: -10px;
    }

    .search {
        background-color: transparent;
        border-radius: 5px;
        width: 200px;
        height: 20px;
        justify-content: center;
        align-items: center;

    }
    button {
        background-color: transparent;
        border: none;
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

    .content-container {
        background-image: url('/imagebackground/background3.webp');
        border-radius: 20px;
        display: flex;
        flex-wrap: wrap;
        justify-content: center;
        gap: 20px;
        text-align: center;
        text-decoration: solid;
        -webkit-text-stroke: 1.5px rgb(251, 253, 253);
       
        
    }

    .box {
      width: 100px;
      height: 150px;
      border-style: solid;
      border-width: 3px;
      border-radius: 11px;
      margin : 20px;
      margin-bottom: 30px;
      text-align: center;
      box-shadow: 0 0 10px rgb(1, 199, 253);
      
      
    }

    .box img {
        border-radius: 8px;
    }

    footer {
        color: rgb(252, 251, 251);
        text-align: center;
        padding: 10px;
        margin-top: 20px;
    }

    .btth{
        text-decoration: none;
    }

    
</style>
 