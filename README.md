<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Follow Me</title>
<style>
body{background:#0f172a;color:white;font-family:sans-serif;text-align:center;margin:0}
.top{background:#2563eb;padding:20px;font-size:24px;font-weight:bold}
.card{background:#1e293b;margin:15px;border-radius:15px;padding:20px}
img{width:90px;height:90px;border-radius:50%;object-fit:cover}
button{background:#2563eb;color:white;border:none;padding:12px 25px;border-radius:10px;font-size:16px}
button.following{background:#22c55e}
.post-img{width:100%;height:220px;border-radius:12px;object-fit:cover}
input{width:90%;padding:12px;margin:8px;border-radius:10px;border:none}
</style>
</head>
<body>
<div class="top">Follow Me</div>

<div class="card">
<img src="https://i.pravatar.cc/150?img=12">
<h2>Nitiminchi Hensley</h2>
<p>@nitiminchi • Gombi, Adamawa</p>
<p>Connect with friends around the world 🌍</p>
<p><b><span id="count">1,250</span></b> Followers • <b>180</b> Following</p>
<button id="followBtn" onclick="follow()">Follow</button>
</div>

<div class="card">
<img class="post-img" src="https://images.unsplash.com/photo-1506905925346-21bda4d32df4?w=600">
<p><b>@nitiminchi</b> Beautiful day in Gombi! ❤️</p>
<button onclick="this.innerText='❤️ Liked!'">🤍 Like</button>
</div>

<div class="card">
<h3>Join Follow Me</h3>
<input placeholder="Your username">
<input placeholder="Your email">
<button>Get Started</button>
</div>

<script>
let following=false;
let count=1250;
function follow(){
  following=!following;
  let btn=document.getElementById('followBtn');
  if(following){btn.innerText='Following ✓';btn.classList.add('following');count++;}
  else{btn.innerText='Follow';btn.classList.remove('following');count--;}
  document.getElementById('count').innerText=count.toLocaleString();
}
</script>
</body>
</html> 
