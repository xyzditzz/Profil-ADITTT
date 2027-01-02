Kantor karyawan ai · HTML
<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Kantor karyawan AI</title>
<meta name="claude:search" content="Aplikasi karyawan AI berbentuk karakter kartun. Pilih karyawan admin, pemasaran, keuangan, HRD, atau jabatan buatan sendiri, lalu beri tugas lewat obrolan.">
<link href="https://fonts.googleapis.com/css2?family=Baloo+2:wght@700&family=Nunito:wght@400;700&display=swap" rel="stylesheet">
<style>
:root{--bg:#dff1f5;--card:#fff;--ink:#17324d;--line:#17324d;--me:#ffe27a;color-scheme:light;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){--bg:#101f30;--card:#1b3048;--ink:#eef6ff;--line:#7fa6c9;--me:#5a4b0c;color-scheme:dark}}
:root[data-theme=dark]{--bg:#101f30;--card:#1b3048;--ink:#eef6ff;--line:#7fa6c9;--me:#5a4b0c;color-scheme:dark}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 Nunito,sans-serif}
main{max-width:640px;margin:auto;padding:16px}
h1,h2{font-family:'Baloo 2',sans-serif;margin:0;line-height:1.2}
#team{display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin:12px 0}
button,input,textarea{font:inherit;color:inherit;background:var(--card);border:2px solid var(--line);border-radius:12px;padding:8px}
button{cursor:pointer;font-weight:700}
#team button{padding:4px;font-size:12px}
#team button[aria-pressed=true]{background:var(--me);box-shadow:0 4px 0 var(--line)}
#team svg{width:100%;max-width:64px;display:block;margin:auto}
#stage{text-align:center}
#hero svg{width:190px}
.eye{transform-origin:center;transform-box:fill-box;animation:blink 4s infinite}
@keyframes blink{95%{transform:scaleY(.1)}}
.busy .mouth{animation:talk .35s infinite alternate;transform-origin:center;transform-box:fill-box}
@keyframes talk{to{transform:scaleY(2.4)}}
@media(prefers-reduced-motion:reduce){*{animation:none!important}}
#log{display:flex;flex-direction:column;gap:8px;margin:12px 0}
.msg{background:var(--card);border:2px solid var(--line);border-radius:16px;padding:8px 12px;white-space:pre-wrap;overflow-wrap:anywhere;max-width:92%}
.me{align-self:flex-end;background:var(--me)}
#chips{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:8px}
#chips button{font-size:13px}
.row{display:flex;gap:8px}
textarea{flex:1;min-width:0;resize:vertical}
#custom{display:flex;gap:8px;margin-bottom:8px}
#custom input{flex:1;min-width:0}
#custom[hidden]{display:none}
#iv{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:8px}#iv input{flex:1;min-width:180px}
#say[aria-pressed=true]{background:var(--me)}
.mouth{transform-box:fill-box;transform-origin:center}
#stage svg{animation:breathe 4s ease-in-out infinite}
@keyframes breathe{50%{transform:translateY(-3px)}}
</style>
</head>
<body>
<main>
<h1>Kantor karyawan AI</h1>
<div id="team"></div>
<div id="stage"><div id="hero"></div><h2 id="name"></h2><div id="job"></div></div>
<div id="log" aria-live="polite"></div>
<div id="custom" hidden><input id="cj" placeholder="Tulis jabatan, mis. desainer" aria-label="Jabatan karyawan kustom"></div>
<div id="iv"><input id="pos" placeholder="Posisi yang dilamar, mis. kasir" aria-label="Posisi wawancara"><button id="start">Mulai wawancara</button><button id="end">Selesai &amp; nilai</button><label>Nilai lolos minimal <input id="min" type="number" min="1" max="100" value="70" style="width:80px;min-width:0;flex:none"></label></div>
<div id="chips"></div>
<div class="row"><textarea id="task" rows="2" placeholder="Tulis tugasnya di sini" aria-label="Tugas"></textarea><button id="send">Kirim</button></div>
<p><button id="say" aria-pressed="false">Suara: mati</button> <button id="clear">Hapus obrolan karyawan ini</button></p>
</main>
<script>
const $=id=>document.getElementById(id);
const K='#2b2320';
// nama, jabatan, baju, kulit, rambut, gaya, perempuan, kacamata, tugas
const staff=[
['Sari','Admin','#b8506e','#e8b491','#2d1c18','bun',1,0,'Buat surat resmi|Susun jadwal kerja|Rapikan notulen rapat|Balas email pelanggan'],
['Bimo','Pemasaran','#c56a2d','#c98e66','#1d1512','short',0,0,'Rencana promosi 1 bulan|Buat 5 ide konten|Analisis target pasar|Tulis teks iklan'],
['Dewi','Keuangan','#2f7d5b','#f0c3a0','#1b1413','long',1,1,'Buat laporan laba rugi|Hitung harga jual|Susun anggaran bulanan|Atur arus kas'],
['Raka','HRD','#34508c','#d9a27c','#241a16','side',0,0,'Buat lowongan kerja|Buat SOP karyawan baru|Form penilaian kinerja|Buat kontrak kerja sederhana'],
['Kiko','Kustom','#6b4f9e','#e2ad88','#3a261c','short',0,1,'Apa yang bisa kamu bantu?|Buat rencana kerja hari ini'],
['Nadia','Customer service','#2a7f8f','#edbd99','#4a2a1e','long',1,0,'Jawab komplain pelanggan|Buat daftar tanya jawab|Skrip layanan chat'],
['Arga','Sales','#8c2f39','#cf9670','#15100e','side',0,0,'Skrip menawarkan produk|Cara menjawab keberatan|Pesan tindak lanjut'],
['Maya','Desain','#444b57','#f2c9a8','#6b3a22','bun',1,1,'Konsep logo|Palet warna merek|Tata letak poster'],
['Dimas','IT','#3d5a45','#d7a07a','#221815','short',0,1,'Bantu perbaiki error|Buat rumus Excel|Rancang website toko'],
['Putri','Penulis','#9a6a1f','#e6b08c','#241713','long',1,0,'Tulis artikel|Terjemahkan ke Inggris|Periksa ejaan tulisan'],
['Hendra','Operasional','#5a4a3f','#c48a62','#3d3a38','side',0,1,'Kelola stok barang|Buat SOP gudang|Jadwal pengiriman'],
['Laras','Legal','#1f3a5f','#ebbb97','#120d0c','bun',1,0,'Draf perjanjian kerja sama|Jelaskan isi kontrak|Surat peringatan']
].map(a=>({n:a[0],j:a[1],c:a[2],k:a[3],r:a[4],h:a[5],f:a[6],g:a[7],t:a[8].split('|')}));
function draw(s){
const back=s.h=='long'?`<path d="M26 56C22 6 98 6 94 56L100 106Q60 118 20 106Z" fill="${s.r}"/>`:s.h=='bun'?`<circle cx="60" cy="14" r="13" fill="${s.r}"/>`:'';
const top=s.h=='side'?'M32 50C24 12 96 8 89 52Q84 30 74 27Q55 42 32 50Z':s.f?'M31 58C23 8 97 8 89 58Q84 32 66 27Q52 42 31 58Z':'M32 48C28 10 92 10 88 48Q80 28 60 30T32 48Z';
const eye=x=>`<g class="eye"><ellipse cx="${x}" cy="54" rx="5" ry="3.2" fill="#fff"/><circle cx="${x}" cy="54" r="2.7" fill="#4a2f22"/><circle cx="${x+1}" cy="53" r=".8" fill="#fff"/></g><path d="M${x-6} 47q6-3 12 0" fill="none" stroke="${s.r}" stroke-width="${s.f?1.6:2.6}" stroke-linecap="round"/>`;
return `<svg viewBox="0 0 120 140" aria-hidden="true">${back}<path d="M10 140Q14 98 48 94H72Q106 98 110 140Z" fill="${s.c}"/><path d="M50 76h20v20q-10 12-20 0Z" fill="${s.k}"/><path d="M50 82q10 9 20 0v6q-10 7-20 0Z" opacity=".15"/><path d="M48 93L60 112 72 93 66 91 60 100 54 91Z" fill="#fff"/><ellipse cx="32" cy="57" rx="5" ry="8" fill="${s.k}"/><ellipse cx="88" cy="57" rx="5" ry="8" fill="${s.k}"/><path d="M32 48C32 14 88 14 88 48V62Q85 86 60 90Q35 86 32 62Z" fill="${s.k}"/><path d="${top}" fill="${s.r}"/>${eye(47)}${eye(73)}<path d="M60 56l-3 11q3 2 6 0" fill="none" stroke="#000" opacity=".3" stroke-width="1.5"/><ellipse cx="43" cy="67" rx="6" ry="3" fill="#e0605a" opacity=".22"/><ellipse cx="77" cy="67" rx="6" ry="3" fill="#e0605a" opacity=".22"/><path class="mouth" d="M50 75q10-3 20 0q-10 9-20 0Z" fill="${s.f?'#b0424f':'#95524a'}"/>${s.g?`<g fill="none" stroke="${K}" stroke-width="1.6"><rect x="38" y="48" width="18" height="13" rx="5"/><rect x="64" y="48" width="18" height="13" rx="5"/><path d="M56 53h8"/></g>`:''}</svg>`}
let cur=0,logs=staff.map(()=>[]),sample=null,busy=false,voice=false;
try{const d=JSON.parse(localStorage.getItem('kantor'));if(d){d.logs.forEach((l,i)=>logs[i]=l);$('cj').value=d.cj||''}}catch(e){}
const save=()=>{try{localStorage.setItem('kantor',JSON.stringify({logs,cj:$('cj').value}))}catch(e){}};
function bubble(text,me){const d=document.createElement('div');d.className='msg'+(me?' me':'');d.textContent=text;$('log').append(d);return d}
function show(){
const s=staff[cur];
[...$('team').children].forEach((b,i)=>b.setAttribute('aria-pressed',i==cur));
$('hero').innerHTML=draw(s);$('name').textContent=s.n;$('job').textContent=s.j=='Kustom'?'Jabatan sesuai keinginan Anda':'Staf '+s.j;
$('custom').hidden=cur!=4;$('log').textContent='';
bubble(`Halo, saya ${s.n}. Mau beri tugas, atau mulai wawancara?`);
logs[cur].forEach(m=>bubble(m.content,m.role=='user'));
$('chips').textContent='';
s.t.forEach(t=>{const b=document.createElement('button');b.textContent=t;b.onclick=()=>send(t);$('chips').append(b)});
}
staff.forEach((s,i)=>{const b=document.createElement('button');b.innerHTML=draw(s)+s.n;b.onclick=()=>{if(!busy){window.speechSynthesis?.cancel();cur=i;show()}};$('team').append(b)});
function speak(t,s){
if(!voice||!window.speechSynthesis)return;
speechSynthesis.cancel();
const u=new SpeechSynthesisUtterance(t);u.lang='id-ID';u.pitch=s.f?1.2:.8;
u.onstart=()=>$('hero').classList.add('busy');u.onend=u.onerror=()=>$('hero').classList.remove('busy');
speechSynthesis.speak(u);
}
async function send(text){
text=text.trim();if(!text||busy)return;
if(!sample){bubble('Karyawan belum bisa menjawab di tampilan ini. Buka halaman ini di claude.ai dalam keadaan masuk akun, tunggu sebentar, lalu kirim lagi.');return}
busy=true;$('send').disabled=true;
const s=staff[cur],job=cur==4?($('cj').value||'asisten serba bisa'):s.j,h=logs[cur];
bubble(text,true);const out=bubble('Sedang mengerjakan…');$('hero').classList.add('busy');
const rule=`Kamu ${s.n}, karyawan AI berkarakter kartun yang ceria dengan jabatan ${job}. Jawab dalam bahasa pengguna, teks biasa tanpa markdown, langsung kerjakan tugasnya dengan teliti. Jika data kurang, tanyakan. Jangan mengaku sudah melakukan tindakan di luar obrolan. Bicaralah alami seperti rekan kerja. Jika diminta wawancara, berperanlah sebagai pewawancara: ajukan tepat satu pertanyaan tiap giliran, tanggapi jawaban singkat, gali lebih dalam, total 8 pertanyaan (perkenalan, pengalaman, keahlian posisi, studi kasus, motivasi, gaji, pertanyaan dari pelamar). Setelah selesai atau diminta menilai, beri skor 1-100 berdasarkan jawaban yang benar-benar diberikan, kelebihan, kekurangan, contoh jawaban lebih baik, dan saran. Jangan menilai hal pribadi seperti usia, agama, suku, atau status keluarga. Hanya saat memberi penilaian akhir wawancara, tulis di baris paling akhir persis: SKOR AKHIR: angka. Jika pelamar menjawab kurang dari 3 pertanyaan, katakan belum bisa dinilai dan jangan tulis baris itu. Jangan memutuskan lolos atau tidak, sistem yang menentukan.`;
const msgs=[{role:'user',content:rule},{role:'assistant',content:'Siap.'},...h.slice(-30),{role:'user',content:text}];
try{
const r=await sample(msgs,{cache:false,onText:({text})=>out.textContent=text});
out.textContent=r.text+(r.truncated?'\n(Terpotong, ketik "lanjutkan".)':'');speak(r.text,s);
let full=r.text;const m=full.match(/SKOR AKHIR\W*(\d{1,3})/i);
if(m){const min=Number($('min').value)||70,ok=Number(m[1])>=min;full+=`\n\n${ok?'✅ LOLOS':'❌ TIDAK LOLOS'} (skor ${m[1]}, minimal ${min})`;out.textContent=full;out.style.borderColor=ok?'#1f9d55':'#d64545';out.style.borderWidth='4px'}
h.push({role:'user',content:text},{role:'assistant',content:full});save();$('task').value='';
}catch(e){
out.textContent=e.code=='rate_limited'?'Terlalu banyak permintaan. Tunggu sebentar lalu kirim lagi.':e.code=='not_granted'?'Izin AI belum diberikan, jadi tugas tidak bisa dikerjakan.':'Tugas gagal dikerjakan. Coba kirim lagi.';
$('task').value=text;
}
busy=false;$('send').disabled=false;$('hero').classList.remove('busy');
}
$('say').onclick=()=>{voice=!voice;$('say').setAttribute('aria-pressed',voice);$('say').textContent='Suara: '+(voice?'nyala':'mati');if(!voice)window.speechSynthesis?.cancel()};
$('start').onclick=()=>send(`Wawancarai saya untuk posisi ${$('pos').value.trim()||'yang sesuai bidangmu'}. Mulai pertanyaan pertama.`);
$('end').onclick=()=>send('Akhiri wawancara dan beri penilaian saya.');
$('send').onclick=()=>send($('task').value);
$('clear').onclick=()=>{if(!busy){logs[cur]=[];save();show()}};
$('cj').oninput=save;
show();
(async()=>{try{sample=await window.claude?.use('sample')}catch(e){}})();
</script>
</body>
</html>
 
