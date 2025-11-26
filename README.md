[index.html.txt](https://github.com/user-attachments/files/23761602/index.html.txt)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>
<style>
  body { margin:0; font-family: 'Arial', sans-serif; line-height:1.6; }
  a { text-decoration: none; color: inherit; }
  header { display:flex; justify-content: space-between; align-items:center; padding: 20px; background:#fff; box-shadow: 0 2px 5px rgba(0,0,0,0.1); position:sticky; top:0; z-index:100;}
  nav a { margin-left: 20px; font-weight:bold; }
  .hero { display:flex; flex-direction:column; justify-content:center; align-items:center; height:80vh; background:#eee; text-align:center; padding:0 20px; }
  .hero h1 { font-size:3rem; margin-bottom:10px; }
  .hero p { font-size:1.2rem; margin-bottom:20px; }
  .hero button { padding:10px 20px; font-size:1rem; cursor:pointer; }
  section { padding:80px 20px; max-width:1200px; margin:0 auto; }
  h2 { text-align:center; margin-bottom:40px; font-size:2rem; }
  .portfolio-items { display:grid; grid-template-columns: repeat(auto-fit,minmax(250px,1fr)); gap:20px; }
  .portfolio-item { background:#f9f9f9; padding:20px; border-radius:10px; text-align:center; }
  .portfolio-item img { width:100%; border-radius:10px; margin-bottom:10px; }
  .skills { display:flex; flex-wrap:wrap; justify-content:center; gap:20px; }
  .skill { background:#f0f0f0; padding:20px; border-radius:10px; width:200px; text-align:center; }
  footer { background:#222; color:#fff; text-align:center; padding:40px 20px; margin-top:40px; }
</style>
</head>
<body>

<header>
  <div class="logo">MyLogo</div>
  <nav>
    <a href="#">Home</a>
    <a href="#">Portfolio</a>
    <a href="#">Skills</a>
    <a href="#">Contact</a>
  </nav>
</header>

<section class="hero">
  <h1>Portfolio</h1>
  <p>こちらは私のポートフォリオです。簡単な自己紹介やキャッチコピーを入れます。</p>
  <button onclick="window.scrollTo({top:document.querySelector('.portfolio').offsetTop, behavior:'smooth'})">下にスクロール</button>
</section>

<section class="portfolio">
  <h2>制作実績</h2>
  <div class="portfolio-items">
    <div class="portfolio-item">
      <img src="https://via.placeholder.com/300x200" alt="作品1">
      <h3>作品タイトル1</h3>
      <p>作品の簡単な説明が入ります。</p>
    </div>
    <div class="portfolio-item">
      <img src="https://via.placeholder.com/300x200" alt="作品2">
      <h3>作品タイトル2</h3>
      <p>作品の簡単な説明が入ります。</p>
    </div>
    <div class="portfolio-item">
      <img src="https://via.placeholder.com/300x200" alt="作品3">
      <h3>作品タイトル3</h3>
      <p>作品の簡単な説明が入ります。</p>
    </div>
  </div>
</section>

<section class="skills">
  <h2>スキル</h2>
  <div class="skills">
    <div class="skill">
      <h3>HTML/CSS</h3>
      <p>ウェブページのコーディングが可能です。</p>
    </div>
    <div class="skill">
      <h3>JavaScript</h3>
      <p>動的なウェブ機能を作れます。</p>
    </div>
    <div class="skill">
      <h3>Photoshop</h3>
      <p>デザイン編集・画像加工が得意です。</p>
    </div>
  </div>
</section>

<footer>
  <p>&copy; 2025 My Portfolio. All rights reserved.</p>
</footer>

</body>
</html>
