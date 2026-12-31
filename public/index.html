<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Xnotz Chat</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, sans-serif; }
    body { background: #080808; color: #fff; display: flex; height: 100vh; overflow: hidden; }
    .sidebar { width: 260px; background: #0f0f0f; border-right: 1px solid #222; display: flex; flex-direction: column; }
    .brand { padding: 18px; font-size: 20px; font-weight: bold; letter-spacing: 2px; text-shadow: 0 0 10px #fff; border-bottom: 1px solid #222; }
    .room-btn { padding: 15px 18px; background: none; border: none; color: #aaa; text-align: left; cursor: pointer; border-bottom: 1px solid #181818; transition: 0.2s; }
    .room-btn.active, .room-btn:hover { background: #1a1a1a; color: #fff; box-shadow: inset 3px 0 0 #fff; }
    .chat-area { flex: 1; display: flex; flex-direction: column; background: #050505; }
    .chat-header { padding: 16px 20px; border-bottom: 1px solid #222; display: flex; justify-content: space-between; align-items: center; }
    .messages { flex: 1; padding: 20px; overflow-y: auto; display: flex; flex-direction: column; gap: 12px; }
    .msg { max-width: 72%; padding: 10px 14px; border-radius: 14px; background: #141414; border: 1px solid #333; box-shadow: 0 0 8px rgba(255,255,255,0.06); word-wrap: break-word; }
    .msg.mine { align-self: flex-end; background: #fff; color: #000; box-shadow: 0 0 14px rgba(255,255,255,0.45); }
    .msg-meta { font-size: 11px; opacity: 0.65; margin-bottom: 4px; }
    .msg img { max-width: 220px; border-radius: 8px; margin-top: 6px; display: block; }
    .msg audio { max-width: 220px; height: 34px; margin-top: 6px; }
    .input-bar { padding: 12px; border-top: 1px solid #222; display: flex; gap: 8px; background: #0c0c0c; align-items: center; }
    input[type="text"] { flex: 1; padding: 10px 14px; border-radius: 20px; border: 1px solid #333; background: #141414; color: #fff; outline: none; }
    input[type="text"]:focus { border-color: #fff; box-shadow: 0 0 8px rgba(255,255,255,0.3); }
    .btn { padding: 9px 14px; border-radius: 20px; border: 1px solid #444; background: #181818; color: #fff; cursor: pointer; }
    .btn.send { background: #fff; color: #000; font-weight: bold; box-shadow: 0 0 10px rgba(255,255,255,0.4); }
    .btn.recording { background: #fff; color: #000; animation: pulse 1s infinite; }
    @keyframes pulse { 0%,100% { box-shadow: 0 0 5px #fff; } 50% { box-shadow: 0 0 18px #fff; } }
    @media (max-width: 600px) { .sidebar { width: 110px; } .brand { font-size: 15px; } }
  </style>
</head>
<body>
  <div class="sidebar">
    <div class="brand">XNOTZ</div>
    <button class="room-btn active" onclick="switchRoom('general', this)"># แชทสาธารณะ</button>
    <button class="room-btn" onclick="switchRoom('secret', this)">🔒 แชทลับ (ลบใน 10 วิ)</button>
  </div>

  <div class="chat-area">
    <div class="chat-header">
      <span id="roomTitle"># แชทสาธารณะ</span>
      <span id="userLabel" style="font-size:12px; opacity:0.7;"></span>
    </div>
    <div class="messages" id="messages"></div>
    <div class="input-bar">
      <input type="file" id="fileInput" hidden onchange="sendFile(event)" />
      <button class="btn" onclick="document.getElementById('fileInput').click()">📎</button>
      <button class="btn" id="micBtn" onclick="toggleRecord()">🎤</button>
      <input type="text" id="msgInput" placeholder="พิมพ์ข้อความ..." onkeypress="if(event.key==='Enter') sendText()" />
      <button class="btn send" onclick="sendText()">ส่ง</button>
    </div>
  </div>

  <script src="/socket.io/socket.io.js"></script>
  <script>
    const socket = io();
    const username = prompt('ตั้งชื่อผู้ใช้ของคุณ:') || 'User_' + Math.floor(Math.random() * 1000);
    document.getElementById('userLabel').innerText = '@' + username;

    let currentRoom = 'general';
    socket.emit('join room', currentRoom);

    function switchRoom(room, el) {
      currentRoom = room;
      document.querySelectorAll('.room-btn').forEach(b => b.classList.remove('active'));
      el.classList.add('active');
      document.getElementById('roomTitle').innerText = el.innerText;
      document.getElementById('messages').innerHTML = '';
      socket.emit('join room', room);
    }

    function sendText() {
      const input = document.getElementById('msgInput');
      if (!input.value.trim()) return;
      socket.emit('chat message', { room: currentRoom, user: username, type: 'text', content: input.value, secret: currentRoom === 'secret' });
      input.value = '';
    }

    function sendFile(e) {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        const isImg = file.type.startsWith('image/');
        socket.emit('chat message', {
          room: currentRoom, user: username,
          type: isImg ? 'image' : 'file',
          fileName: file.name, content: reader.result,
          secret: currentRoom === 'secret'
        });
      };
      reader.readAsDataURL(file);
      e.target.value = '';
    }

    let mediaRecorder, chunks = [];
    async function toggleRecord() {
      const btn = document.getElementById('micBtn');
      if (!mediaRecorder || mediaRecorder.state === 'inactive') {
        const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
        mediaRecorder = new MediaRecorder(stream);
        chunks = [];
        mediaRecorder.ondataavailable = e => chunks.push(e.data);
        mediaRecorder.onstop = () => {
          const blob = new Blob(chunks, { type: 'audio/webm' });
          const reader = new FileReader();
          reader.onload = () => {
            socket.emit('chat message', { room: currentRoom, user: username, type: 'audio', content: reader.result, secret: currentRoom === 'secret' });
          };
          reader.readAsDataURL(blob);
          stream.getTracks().forEach(t => t.stop());
        };
        mediaRecorder.start();
        btn.classList.add('recording');
      } else {
        mediaRecorder.stop();
        btn.classList.remove('recording');
      }
    }

    socket.on('chat message', (data) => {
      const box = document.getElementById('messages');
      const div = document.createElement('div');
      div.className = 'msg' + (data.user === username ? ' mine' : '');

      let body = '';
      if (data.type === 'text') body = `<div>${data.content}</div>`;
      else if (data.type === 'image') body = `<img src="${data.content}" />`;
      else if (data.type === 'audio') body = `<audio controls src="${data.content}"></audio>`;
      else body = `<a href="${data.content}" download="${data.fileName}" style="color:inherit;">📄 ${data.fileName}</a>`;

      div.innerHTML = `<div class="msg-meta">@${data.user} ${data.secret ? '• 🔥 ลบใน 10 วิ' : ''}</div>${body}`;
      box.appendChild(div);
      box.scrollTop = box.scrollHeight;

      if (data.secret) setTimeout(() => div.remove(), 10000);
    });
  </script>
</body>
</html>
