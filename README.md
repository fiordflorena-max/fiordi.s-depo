<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Meme Viral Generator</title>
<style>
body { font-family: Arial, sans-serif; text-align: center; padding: 20px; background: #f2f2f2; }
canvas { border: 2px solid #333; margin-top: 20px; max-width: 100%; }
input, button { padding: 10px; margin: 5px; font-size: 16px; }
</style>
</head>
<body>

<h1>Meme Viral Generator 😎</h1>
<input type="file" id="imageUpload" accept="image/*"><br>
<input type="text" id="topText" placeholder="Top Text"><br>
<input type="text" id="bottomText" placeholder="Bottom Text"><br>
<button id="generateBtn">Krijo Meme</button><br>
<canvas id="memeCanvas" width="400" height="400"></canvas><br>
<button id="downloadBtn">Shkarko Meme</button>

<script>
const imageUpload = document.getElementById('imageUpload');
const topText = document.getElementById('topText');
const bottomText = document.getElementById('bottomText');
const generateBtn = document.getElementById('generateBtn');
const downloadBtn = document.getElementById('downloadBtn');
const canvas = document.getElementById('memeCanvas');
const ctx = canvas.getContext('2d');

let img = new Image();

imageUpload.addEventListener('change', (e) => {
const file = e.target.files[0];
const reader = new FileReader();
reader.onload = function(event) {
img.src = event.target.result;
}
reader.readAsDataURL(file);
});

img.onload = () => {
drawMeme();
}

function drawMeme() {
ctx.clearRect(0, 0, canvas.width, canvas.height);
ctx.drawImage(img, 0, 0, canvas.width, canvas.height);

ctx.font = "30px Impact";
ctx.fillStyle = "white";
ctx.strokeStyle = "black";
ctx.lineWidth = 3;
ctx.textAlign = "center";

ctx.fillText(topText.value.toUpperCase(), canvas.width/2, 40);
ctx.strokeText(topText.value.toUpperCase(), canvas.width/2, 40);

ctx.fillText(bottomText.value.toUpperCase(), canvas.width/2, canvas.height - 20);
ctx.strokeText(bottomText.value.toUpperCase(), canvas.width/2, canvas.height - 20);
}

generateBtn.addEventListener('click', drawMeme);

downloadBtn.addEventListener('click', () => {
const link = document.createElement('a');
link.download = 'meme.png';
link.href = canvas.toDataURL();
link.click();
});
</script>

</body>
</html>
