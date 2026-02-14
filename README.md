<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<title>Caja Mágica 💝</title>
<style>
body{
  background: linear-gradient(135deg,#ff758c,#ff7eb3);
  display:flex;
  justify-content:center;
  align-items:center;
  height:100vh;
  font-family:sans-serif;
  overflow:hidden;
}

.box{
  width:200px;
  height:200px;
  background:#ff4d6d;
  position:relative;
  cursor:pointer;
  transition:0.5s;
  display:flex;
  justify-content:center;
  align-items:center;
  color:white;
  font-weight:bold;
  border-radius:15px;
}

.lid{
  width:200px;
  height:50px;
  background:#e63950;
  position:absolute;
  top:-50px;
  left:0;
  border-radius:15px 15px 0 0;
  transition:0.5s;
}

.photos{
  display:none;
  position:absolute;
  top:50%;
  transform:translateY(-50%);
  gap:10px;
}

.photos img{
  width:120px;
  height:120px;
  border-radius:15px;
  box-shadow:0 5px 15px rgba(0,0,0,0.3);
  transition:0.5s;
}

.open .lid{
  transform:rotateX(150deg);
}

.open .photos{
  display:flex;
}
</style>
</head>
<body>

<div class="box" onclick="openBox()">
  <div class="lid"></div>
  Haz clic 💖
  <div class="photos">
    <img src="https://via.placeholder.com/150">
    <img src="https://via.placeholder.com/150">
    <img src="https://via.placeholder.com/150">
  </div>
</div>

<script>
function openBox(){
  document.querySelector(".box").classList.toggle("open");
}
</script>

</body>
</html>
