# xin-l-ii

<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Một lời xin lỗi...</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-height: 100vh;
  background: linear-gradient(145deg, #080b18, #17162c, #242039);
  color: #eee7ff;
  font-family: Georgia, serif;
  overflow-x: hidden;
}

.stars {
  position: fixed;
  inset: 0;
  pointer-events: none;
  background-image:
    radial-gradient(#d8caff 1px, transparent 1px),
    radial-gradient(#aaa0d8 1px, transparent 1px);
  background-size: 90px 90px, 130px 130px;
  opacity: .25;
  animation: stars 8s linear infinite;
}

@keyframes stars {
  from { transform: translateY(0); }
  to { transform: translateY(90px); }
}

.container {
  width: min(90%, 650px);
  margin: 0 auto;
  padding: 65px 0;
  text-align: center;
}

h1 {
  font-size: 30px;
  font-weight: normal;
  color: #e3d4ff;
}

.subtitle {
  color: #b8abc9;
  font-style: italic;
  line-height: 1.8;
}

button {
  border: 1px solid #bba8df;
  background: #292440;
  color: white;
  padding: 13px 25px;
  border-radius: 25px;
  font-size: 15px;
  cursor: pointer;
  margin-top: 25px;
  transition: .3s;
}

button:hover {
  background: #50416c;
  transform: scale(1.05);
}

.section {
  display: none;
  text-align: left;
  line-height: 2;
  font-size: 17px;
  padding: 25px;
  margin-top: 25px;
  background: rgba(255,255,255,.045);
  border: 1px solid rgba(210,190,255,.15);
  border-radius: 15px;
  animation: appear 1.5s ease;
}

.section.active {
  display: block;
}

@keyframes appear {
  from {
    opacity: 0;
    transform: translateY(25px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

h2 {
  color: #d6bfff;
  font-size: 21px;
  font-weight: normal;
}

.heart {
  text-align: center;
  font-size: 35px;
  color: #d9b8f5;
  margin-top: 25px;
}

.footer {
  color: #bcaed2;
  text-align: center;
  font-style: italic;
  margin-top: 45px;
  line-height: 2;
}

</style>
</head>

<body>

<div class="stars"></div>

<div class="container">

  <h1>Một lời xin lỗi...</h1>

  <p class="subtitle">
    Tui xin lỗi, tui tạo một cái mã QR này<br>
    để tui giãi bày hết những nút thắt trong lòng<br>
    từ bữa đó đến bây giờ.
  </p>

  <button onclick="start()">Bắt đầu đọc ♡</button>

  <div id="part1" class="section">
    <h2>Đầu tiên...</h2>
    Tui xin lỗi bạn vì trước kia đã làm bạn buồn,
    đã quên đi từng cái nhỏ nhặt và cả những điều quan trọng.

    Có lẽ lúc đó tui đã không đủ tinh tế để nhận ra
    những điều bạn cần, những điều bạn quan tâm.

    Bạn từng nói bạn là người tồi, nhưng tui muốn nói rằng
    bạn không hề tồi một chút nào cả.

    Người cần nhìn nhận lại bản thân chính là tui.
    Tui xin lỗi vì đã không biết trân trọng những điều
    mà bạn từng dành cho tui.
    <br><br>
    <button onclick="next(2)">Tiếp tục...</button>
  </div>

  <div id="part2" class="section">
    <h2>Thứ hai...</h2>
    Từ khi bạn thốt ra lời dừng lại đó đến tận bây giờ,
    tui vẫn còn áy náy vì đã không thể ở bên cạnh bạn
    một cách tốt nhất.

    Tui xin lỗi vì đã làm bạn buồn.
    Trước kia, tui còn suy nghĩ chưa chín chắn,
    chưa biết cách quan tâm và thấu hiểu,
    nên đã nhiều lần khiến bạn giận, bạn hờn và bạn buồn.

    Có những chuyện lúc xảy ra tui không nhận ra
    nó quan trọng đến nhường nào.
    Đến khi nhìn lại, tui mới hiểu rằng
    đôi khi một lời nói hay một hành động nhỏ
    cũng có thể khiến người khác tổn thương.

    Tui không viết những dòng này để mong bạn phải
    tha thứ hay quay trở lại.
    Tui chỉ muốn một lần được nói hết những điều
    mà trước đây tui chưa đủ can đảm để nói.

    Tui thật sự xin lỗi.
    <br><br>
    <button onclick="next(3)">Đọc tiếp...</button>
  </div>

  <div id="part3" class="section">
    <h2>Và cuối cùng...</h2>
    Tui chúc bạn luôn hạnh phúc,
    không còn muộn phiền và luôn tìm được
    những điều tốt đẹp trong cuộc sống.

    Mong rằng những ngày tháng sau này,
    bạn sẽ luôn có thật nhiều niềm vui,
    gặp được những người thật lòng trân trọng bạn
    và được yêu thương theo cách mà bạn xứng đáng.

    Dù sau này chúng ta có còn đồng hành
    hay chỉ trở thành một phần ký ức của nhau,
    tui vẫn mong bạn có một cuộc sống thật bình yên.

    Cảm ơn bạn vì đã từng xuất hiện,
    từng dành thời gian, sự quan tâm
    và những điều tốt đẹp cho tui.

    Có lẽ tui không thể thay đổi những chuyện đã qua,
    nhưng tui sẽ ghi nhớ và học cách trưởng thành hơn
    từ những điều đó.

    Tui không mong bạn phải trả lời những dòng này.
    Chỉ mong khi đọc xong, bạn hiểu được
    rằng lời xin lỗi này thật lòng,mong bạn tha thứ cho lỗi lầm của tui đã gây ra cho bạn.
    <div class="heart">♡</div>
    <div class="footer">
      Tui luôn mong bạn hạnh phúc...<br>
      Cảm ơn bạn vì tất cả.
    </div>
  </div>

</div>

<script>
function start() {
  document.querySelector("button").style.display = "none";
  document.getElementById("part1").classList.add("active");
}

function next(number) {
  document.querySelectorAll(".section").forEach(section => {
    section.classList.remove("active");
  });

  document.getElementById("part" + number).classList.add("active");

  window.scrollTo({
    top: 0,
    behavior: "smooth"
  });
}
</script>

</body>
</html>
