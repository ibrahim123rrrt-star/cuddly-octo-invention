const http = require('http');
const fs = require('fs');
const path = require('path');
const { WebSocketServer } = require('ws');

const server = http.createServer((req, res) => {
  const file = path.join(__dirname, 'public', 'index.html');
  res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
  fs.createReadStream(file).pipe(res);
});

const wss = new WebSocketServer({ server });
const users = new Map(); // phone -> socket
const codes = new Map(); // phone -> { code, exp, tries }

// এসএমএস পাঠানোর জায়গা। এখন কোডটি সার্ভারের টার্মিনালে দেখায়।
// সত্যিকারের এসএমএসের জন্য এখানে Twilio বা অন্য এসএমএস সার্ভিসের কল বসান।
function sendSms(phone, text) {
  const sid = process.env.TWILIO_SID;
  const token = process.env.TWILIO_TOKEN;
  const from = process.env.TWILIO_FROM;
  if (!sid || !token || !from) {
    console.log('SMS to ' + phone + ': ' + text);
    return;
  }
  fetch('https://api.twilio.com/2010-04-01/Accounts/' + sid + '/Messages.json', {
    method: 'POST',
    headers: {
      Authorization: 'Basic ' + Buffer.from(sid + ':' + token).toString('base64'),
      'Content-Type': 'application/x-www-form-urlencoded'
    },
    body: new URLSearchParams({ To: phone, From: from, Body: text })
  }).then(r => {
    if (!r.ok) r.text().then(t => console.log('SMS error', t));
  }).catch(e => console.log('SMS error', e.message));
}

function sendUsers() {
  const list = JSON.stringify({ type: 'users', users: [...users.keys()] });
  users.forEach(s => s.send(list));
}

wss.on('connection', ws => {
  ws.on('message', raw => {
    let m;
    try { m = JSON.parse(raw); } catch { return; }
    if (m.type === 'requestCode') {
      const phone = String(m.phone || '').replace(/[^0-9+]/g, '');
      if (phone.length < 8) {
        ws.send(JSON.stringify({ type: 'error', text: 'সঠিক নাম্বার দিন' }));
        return;
      }
      const code = String(Math.floor(100000 + Math.random() * 900000));
      codes.set(phone, { code, exp: Date.now() + 5 * 60 * 1000, tries: 0 });
      sendSms(phone, 'আপনার imo কোড: ' + code);
      ws.send(JSON.stringify({ type: 'codeSent', phone, demoCode: process.env.TWILIO_SID ? undefined : code }));
    } else if (m.type === 'verify') {
      const phone = String(m.phone || '').replace(/[^0-9+]/g, '');
      const c = codes.get(phone);
      if (!c || c.exp < Date.now() || c.tries >= 5) {
        ws.send(JSON.stringify({ type: 'error', text: 'কোডের মেয়াদ শেষ, আবার কোড নিন' }));
        return;
      }
      c.tries++;
      if (c.code !== String(m.code).trim()) {
        ws.send(JSON.stringify({ type: 'error', text: 'কোড ভুল হয়েছে' }));
        return;
      }
      codes.delete(phone);
      if (users.has(phone)) users.get(phone).close();
      ws.name = phone;
      users.set(phone, ws);
      ws.send(JSON.stringify({ type: 'loggedIn', phone }));
      sendUsers();
    } else if (!ws.name) {
      return;
    } else if (m.type === 'chat') {
      const out = JSON.stringify({ type: 'chat', from: ws.name, text: String(m.text).slice(0, 1000) });
      users.forEach(s => s.send(out));
    } else if (['offer', 'answer', 'ice', 'hangup'].includes(m.type)) {
      const target = users.get(m.to);
      if (target) target.send(JSON.stringify({ ...m, from: ws.name }));
    }
  });
  ws.on('close', () => {
    if (ws.name && users.get(ws.name) === ws) { users.delete(ws.name); sendUsers(); }
  });
});

server.listen(process.env.PORT || 3000, () => console.log('চালু: http://localhost:3000'));
