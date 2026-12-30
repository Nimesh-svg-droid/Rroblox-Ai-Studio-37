# Roblox-Ai-Studio-37
Let's hope you are a billionaire 
<!DOCTYPE html><html lang="en"><head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Roblox Ai Studio 37</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Roboto,Arial;color:#fff;
background:linear-gradient(160deg,#12002f,#001a33,#2b0033);min-height:100vh;padding-bottom:90px}
h2{text-align:center}.banner{margin:12px;padding:16px;border-radius:24px;font-weight:bold;text-align:center;
background:linear-gradient(90deg,#ff2e88,#00c6ff)}
.card{margin:14px;padding:18px;border-radius:28px;background:rgba(255,255,255,.14);
backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);
border:1px solid rgba(255,255,255,.35);box-shadow:0 8px 32px rgba(0,0,0,.35)}
button{background:rgba(255,255,255,.22);color:#fff;border:1px solid rgba(255,255,255,.4);
padding:12px 15px;margin:5px;border-radius:22px;font-weight:bold;backdrop-filter:blur(10px)}
.primary{background:#ff2e88}input,select,textarea{width:100%;padding:13px;margin:6px 0;border-radius:18px;
border:1px solid rgba(255,255,255,.35);background:rgba(255,255,255,.18);color:#fff}
option{color:#000}.tab{display:none}.active{display:block}
nav{position:fixed;bottom:10px;left:8px;right:8px;display:flex;overflow:auto;gap:4px;
padding:10px;border-radius:28px;background:rgba(255,255,255,.16);backdrop-filter:blur(20px);
border:1px solid rgba(255,255,255,.35)}nav button{white-space:nowrap;font-size:12px}
a{display:block;color:#fff;text-decoration:none;padding:14px;margin:8px 0;border-radius:20px;
background:rgba(255,255,255,.18);font-weight:bold}
video,canvas,iframe{width:100%;border-radius:20px;border:0}iframe{height:360px}
#scenes img{width:31%;margin:1%;border-radius:12px}
</style></head><body>
<h2>🎮 Roblox Ai Studio 37</h2>
<div class="banner">🎓 FREE AI Video Editing Course<br>Follow my Social Media to Unlock</div>

<section id="video" class="tab active"><div class="card"><h3>🎬 Video Maker</h3>
<textarea id="vp" placeholder="Type your new story prompt..."></textarea>
<button onclick="vp.value='Vex enters same background, finds secret door, hero runs, funny ending'">💡 Suggest One</button>
<select id="dest"><option>YouTube</option><option>Facebook</option><option>WhatsApp</option><option>TikTok</option><option>Instagram</option></select>
<select id="type"><option>YouTube Short</option><option>Facebook Reel</option><option>TikTok Video</option><option>YouTube Long Video</option></select>
<select><option>9:16</option><option>16:9</option><option>1:1</option></select>
<select><option>15 sec</option><option>30 sec</option><option>60 sec</option></select>
<p>Upload reference video: frames, background, characters taken from this. Story only changes.</p>
<input type="file" id="file" accept="video/*"><video id="vid" controls></video>
<button onclick="makeScenes()">📸 Take 6 Frames</button><div id="scenes"></div>
<textarea id="story" placeholder="Story lines, 1 line = 1 scene, caption in MIDDLE&#10;Vex: Who opened my door?&#10;Hero: It was me!"></textarea>
<select id="voiceType"><option value="0.5">😈 Villain Voice</option><option value="1.8">👦 Kid Voice</option><option value="1">🦸 Hero Voice</option><option value="0.8">🤖 Robot Voice</option></select>
<button class="primary" onclick="playStory()">▶️ Play With Voice</button>
<button class="primary" onclick="downloadStory()">⬇️ Download Video</button>
<canvas id="cv" width="720" height="1280"></canvas></div></section>

<section id="prompt" class="tab"><div class="card"><h3>✍️ Prompt Maker</h3>
<textarea id="idea" placeholder="Type idea or voice command..."></textarea>
<button onclick="voiceCmd()">🎤 Voice Command</button>
<button class="primary" onclick="makePrompt()">Create Prompt</button><p id="out"></p></div></section>

<section id="char" class="tab"><div class="card"><h3>🧑 My Character Lab</h3>
<input id="cname" placeholder="Character name e.g. Vex">
<input id="clink" placeholder="Paste character link">
<select><option>Voice Server: Villain</option><option>Voice Server: Hero</option><option>Voice Server: Kid</option><option>Voice Server: Robot</option></select>
<button class="primary" onclick="saveChar()">Save Character</button><p id="charOut"></p></div></section>

<section id="lib" class="tab"><div class="card"><h3>📚 My Library</h3><div id="library">Saved prompts and characters show here.</div></div></section>

<section id="audio" class="tab"><div class="card"><h3>🎤 Audios</h3>
<iframe src="https://open.spotify.com/embed/playlist/37i9dQZF1DXcBWIGoYBM5M"></iframe>
<button onclick="rec()">● Record Voice</button><button onclick="stopRec()">■ Stop</button>
<button onclick="playVoice(1.6)">👦 Kid</button><button onclick="playVoice(0.6)">😈 Villain</button>
<button onclick="playVoice(1)">🎤 Normal</button><p id="amsg"></p></div></section>

<section id="games" class="tab"><div class="card"><h3>🎮 Games + ⭐ Earn Credits</h3>
<p>Credits: <b id="credits">0</b></p>
<button onclick="earn(1)">👆 Tap Game +1</button>
<button onclick="earn(10)">▶️ Follow Social +10</button>
<button onclick="earn(5)">🎬 Make Video +5</button>
<p>100 Credits = Pro Frame Pack Free</p></div></section>

<section id="social" class="tab"><div class="card"><h3>🔗 Social Media</h3>
<a href="https://www.youtube.com/channel/UCMt2r15V6X3uspPSTG72SqA">▶️ YouTube</a>
<a href="https://www.tiktok.com/@roblox.ai.studio37">🎵 TikTok</a>
<a href="https://www.facebook.com/share/1E4RXxQxpT/">📘 Facebook</a>
<a href="https://www.instagram.com/rob.loxaistudio">📸 Instagram</a>
<a href="https://whatsapp.com/channel/0029VbEAnrtCcW4iR4uX4z0F">💬 WhatsApp Channel</a></div></section>

<nav>
<button onclick="show('video')">🎬 Video</button><button onclick="show('prompt')">✍️ Prompt</button>
<button onclick="show('char')">🧑 Character</button><button onclick="show('lib')">📚 Library</button>
<button onclick="show('audio')">🎤 Audios</button><button onclick="show('games')">🎮 Games</button>
<button onclick="show('social')">🔗 Social</button></nav>

<script>
let frames=[],credit=+localStorage.credits||0;credits.textContent=credit;
function show(id){document.querySelectorAll('.tab').forEach(t=>t.classList.remove('active'));document.getElementById(id).classList.add('active');scrollTo(0,0)}
function earn(n){credit+=n;localStorage.credits=credit;credits.textContent=credit;alert('+'+n+' Credits ⭐')}
file.onchange=e=>vid.src=URL.createObjectURL(e.target.files[0]);
async function makeScenes(){frames=[];scenes.innerHTML='';
for(let i=0;i<6;i++){vid.currentTime=vid.duration*i/6+.1;await new Promise(r=>vid.onseeked=r);
let c=document.createElement('canvas');c.width=720;c.height=1280;
c.getContext('2d').drawImage(vid,0,0,720,1280);frames.push(c);
let im=new Image();im.src=c.toDataURL();scenes.appendChild(im)}alert('6 Frames Ready ✅')}
function drawScene(i){let lines=story.value.split('\n').filter(x=>x.trim()),x=cv.getContext('2d');
if(frames.length)x.drawImage(frames[i%frames.length],0,0,720,1280);
x.fillStyle='rgba(0,0,0,.6)';x.fillRect(30,540,660,200);x.fillStyle='#fff';
x.font='bold 50px Arial';x.textAlign='center';x.fillText(lines[i]||'',360,650,620)}
async function playStory(){let lines=story.value.split('\n').filter(x=>x.trim());
for(let i=0;i<lines.length;i++){drawScene(i);let u=new SpeechSynthesisUtterance(lines[i]);
u.pitch=+voiceType.value;speechSynthesis.speak(u);await new Promise(r=>setTimeout(r,2500))}earn(5)}
function downloadStory(){let r=new MediaRecorder(cv.captureStream(30)),ch=[];
r.ondataavailable=e=>ch.push(e.data);r.onstop=()=>{let a=document.createElement('a');
a.href=URL.createObjectURL(new Blob(ch,{type:'video/webm'}));a.download='roblox-ai-studio37.webm';a.click()};
r.start();playStory().then(()=>setTimeout(()=>r.stop(),400))}
function voiceCmd(){let R=new(window.SpeechRecognition||webkitSpeechRecognition)();
R.onresult=e=>idea.value=e.results[0][0].transcript;R.start()}
function makePrompt(){out.textContent='Pro Prompt: Same characters, background and frames from reference video, new story: '+idea.value+', cinematic, caption in middle, '+type.value+' for '+dest.value;
library.innerHTML+='<p>✍️ '+out.textContent+'</p>'}
function saveChar(){charOut.textContent='Saved: '+cname.value;library.innerHTML+='<p>🧑 '+cname.value+' - '+clink.value+'</p>'}
let recd,chunks=[],url;
async function rec(){let s=await navigator.mediaDevices.getUserMedia({audio:true});
recd=new MediaRecorder(s);chunks=[];recd.ondataavailable=e=>chunks.push(e.data);
recd.onstop=()=>{url=URL.createObjectURL(new Blob(chunks));amsg.textContent='Voice saved ✅'};
recd.start();amsg.textContent='Recording...'}
function stopRec(){recd.stop()}
function playVoice(rate){let a=new Audio(url);a.playbackRate=rate;a.preservesPitch=false;a.play()}
</script></body></html>
