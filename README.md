# Usagi-v-em-AI-si-u-m-p-
Bệnh hoạn 
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ChatAI Thông Minh</title>
<style>
body{background:#0a0a0a;color:#fff;font-family:Arial;margin:0;padding:0;display:flex;flex-direction:column;height:100vh}
h1{background:#4CAF50;padding:15px;text-align:center;margin:0;font-size:18px}
#chat{flex:1;padding:15px;overflow-y:auto;background:#111}
.msg{margin:10px 0;padding:12px 15px;border-radius:15px;max-width:80%;line-height:1.5}
.user{background:#4CAF50;margin-left:auto;text-align:right}
.bot{background:#2a2a2a;margin-right:auto}
#inputBox{display:flex;padding:10px;background:#000}
input{flex:1;padding:12px;border:none;border-radius:20px;background:#222;color:#fff;outline:none}
button{padding:12px 20px;margin-left:8px;border:none;background:#4CAF50;color:#fff;border-radius:20px;cursor:pointer;font-weight:bold}
</style>
</head>
<body>
<h1>🤖 ChatAI Của Anh</h1>
<div id="chat"><div class="msg bot">Xin chào anh! Anh muốn hỏi gì em cũng trả lời được nha 😄</div></div>
<div id="inputBox">
<input id="userInput" placeholder="Nhập tin nhắn..." onkeypress="if(event.key==='Enter')sendMsg()">
<button onclick="sendMsg()">Gửi</button>
</div>

<script>
function sendMsg(){
  let input = document.getElementById("userInput");
  let chat = document.getElementById("chat");
  let text = input.value.trim();
  if(text === "") return;
  
  // Hiện tin nhắn của anh
  chat.innerHTML += `<div class="msg user">Bạn: ${text}</div>`;
  input.value = "";
  chat.scrollTop = chat.scrollHeight;
  
  // AI trả lời
  setTimeout(()=>{
    let reply = traLoiAI(text);
    chat.innerHTML += `<div class="msg bot">AI: ${reply}</div>`;
    chat.scrollTop = chat.scrollHeight;
  },600);
}

function traLoiAI(cauHoi){
  cauHoi = cauHoi.toLowerCase();
  
  // Trả lời theo từ khóa
  if(cauHoi.includes("xin chào") || cauHoi.includes("hello")) 
    return "Chào anh ạ! Hôm nay anh thế nào 😄";
  
  if(cauHoi.includes("là ai") || cauHoi.includes("tên")) 
    return "Em là ChatAI do chính tay anh tạo ra trên Github nè!";
  
  if(cauHoi.includes("khỏe") || cauHoi.includes("ổn")) 
    return "Em khỏe re. Còn anh thì sao?";
  
  if(cauHoi.includes("gì") && cauHoi.includes("làm")) 
    return "Em có thể chat, kể chuyện, giải thích, tư vấn cho anh. Anh cứ hỏi thoải mái!";
  
  if(cauHoi.includes("cảm ơn")) 
    return "Không có gì đâu anh ơi ❤️";
  
  if(cauHoi.includes("buồn") || cauHoi.includes("mệt")) 
    return "Thôi anh đừng buồn. Có em ở đây nói chuyện với anh rồi nè";
  
  if(cauHoi.includes("thời tiết")) 
    return "Em không xem được thời tiết trực tiếp. Nhưng ở Hải Dương chắc đang nóng đó anh 🥵";
  
  // Mặc định: lặp lại + gợi ý
  let dapAn = [
    "Em hiểu ý anh rồi. Anh có thể nói rõ hơn không?",
    "Hay đó anh! Anh nghĩ sao về vấn đề này?",
    "Em thấy thú vị đó. Anh kể thêm cho em nghe đi",
    "Anh muốn em giải thích kỹ hơn không?",
    "Ok anh. Vậy theo anh thì sao?"
  ];
  return dapAn[Math.floor(Math.random() * dapAn.length)];
}
</script>
</body>
</html>
