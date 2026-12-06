<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chữ phát sáng</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  html, body { height: 100%; overflow: hidden; background: #000; font-family: sans-serif; }
  #bg { position: fixed; inset: 0; width: 100%; height: 100%; object-fit: cover; filter: brightness(0.5); }
  #t { position: fixed; left: 0; right: 0; padding: 0 20px; text-align: center; opacity: 0; transition: opacity 0.4s; }
  #t.do { top: 42%; font-size: 40px; font-weight: bold; text-transform: uppercase; color: #ff3b3b; text-shadow: 0 0 6px #f00, 0 0 18px #f00; }
  #t.trang { top: 12%; font-size: 20px; font-weight: 500; color: #fff; text-shadow: 0 0 8px #fff, 0 0 20px #8ab4ff; }
  #btn { position: fixed; left: 50%; top: 50%; transform: translate(-50%, -50%); z-index: 2; padding: 15px 40px; font-size: 20px; color: #fff; background: rgba(0,0,0,0.6); border: 1px solid #fff; border-radius: 30px; cursor: pointer; }
</style>
</head>
<body>
<img id="bg" src="TEN_ANH.jpg" alt="">
<div id="t"></div>
<button id="btn">▶ Bấm để phát</button>

<script>
// Phần mở đầu: chữ ĐỎ phát sáng theo nhịp video
const MO_DAU = [
  [0.0, "Với"],
  [0.2, "Em"],
  [0.4, "Anh"],
  [0.7, "Chỉ"],
  [1.0, "Là"],
  [1.3, "Gì?"],
  [2.0, "Thằng Bạn Thân"],
  [2.9, "Thôi"],
  [3.3, "Không"]
];

// Phần chính: lời bài hát chữ TRẮNG phát sáng ở phía trên
const CHINH = [
  [3.9,  "Thuốc tây cùng lá cây"],
  [5.9,  "Nó chỉ làm em quá cao để xuống đây"],
  [8.9,  "Anh chìm bao nhiêu đắm say đắm say"],
  [11.6, "Em còn không muốn nắm tay nắm tay"],
  [14.4, "Nói anh nghe chuyện đắng cay đắng cay"],
  [17.0, "Mỗi khi theo người ta đi đó đây cùng gió mây"]
];

const HET = 19.8; // Giây kết thúc rồi lặp lại

const t = document.getElementById('t');
let hen = [];

function hien(chu, kieu) {
  t.style.transition = 'none';
  t.style.opacity = 0;
  t.className = kieu;
  t.textContent = chu;
  t.offsetHeight;
  t.style.transition = '';
  t.style.opacity = 1;
}

function chay() {
  hen.forEach(clearTimeout);
  hen = [];
  MO_DAU.forEach(([s, c]) => hen.push(setTimeout(() => hien(c, 'do'), s * 1000)));
  CHINH.forEach(([s, c]) => hen.push(setTimeout(() => hien(c, 'trang'), s * 1000)));
  hen.push(setTimeout(() => { t.style.opacity = 0; }, (HET - 0.3) * 1000));
  hen.push(setTimeout(chay, HET * 1000));
}

document.getElementById('btn').onclick = e => { e.target.remove(); chay(); };
</script>
</body>
</html>
