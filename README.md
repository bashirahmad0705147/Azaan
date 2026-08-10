<!DOCTYPE html>
<html lang="ps" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>اذان | Azaan</title>
<meta name="theme-color" content="#087f5b">
<style>
*{box-sizing:border-box}
body{
  margin:0;
  font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Arial,sans-serif;
  background:#f2f7f4;
  color:#17221c;
}
.header{
  background:#087f5b;
  color:white;
  text-align:center;
  padding:25px 15px;
}
.header h1{margin:0;font-size:32px}
.container{max-width:600px;margin:auto;padding:15px}
.card{
  background:white;
  border-radius:18px;
  padding:18px;
  margin-bottom:15px;
  box-shadow:0 3px 12px #00000012;
}
.location{
  font-weight:bold;
  margin-bottom:12px;
}
button{
  width:100%;
  border:0;
  border-radius:13px;
  padding:14px;
  font-size:17px;
  font-weight:bold;
  background:#087f5b;
  color:white;
}
.next{
  background:#e4f5ed;
  border-radius:15px;
  padding:17px;
}
.next h2{margin:8px 0}
.prayer{
  display:flex;
  justify-content:space-between;
  align-items:center;
  padding:15px 0;
  border-bottom:1px solid #eee;
}
.prayer:last-child{border-bottom:0}
.name{font-weight:bold;font-size:17px}
.arabic{color:#777;font-size:13px}
.time{font-size:19px;font-weight:bold}
select{
  width:100%;
  padding:12px;
  border-radius:10px;
  border:1px solid #ccc;
  font-size:16px;
}
</style>
</head>
<body>
<div class="header">
<h1>🕌 اذان</h1>
<div id="date">--</div>
</div>
<div class="container">
<div class="card">
<div class="location" id="location">📍 Location not detected</div>
<button onclick="getLocation()">📍 Use My Location</button>
</div>
<div class="next">
<div>لمونځ وروسته</div>
<h2 id="nextPrayer">--</h2>
<div id="countdown">--</div>
</div>
<div class="card">
<h2>🕌 د لمانځه وختونه</h2>
<div class="prayer">
<div><div class="name">فجر</div><div class="arabic">الفجر</div></div>
<div class="time" id="fajr">--:--</div>
</div>
<div class="prayer">
<div><div class="name">لمر ختل</div><div class="arabic">الشروق</div></div>
<div class="time" id="sunrise">--:--</div>
</div>
<div class="prayer">
<div><div class="name">ظهر</div><div class="arabic">الظهر</div></div>
<div class="time" id="dhuhr">--:--</div>
</div>
<div class="prayer">
<div><div class="name">عصر</div><div class="arabic">العصر</div></div>
<div class="time" id="asr">--:--</div>
</div>
<div class="prayer">
<div><div class="name">مغرب</div><div class="arabic">المغرب</div></div>
<div class="time" id="maghrib">--:--</div>
</div>
<div class="prayer">
<div><div class="name">عشاء</div><div class="arabic">العشاء</div></div>
<div class="time" id="isha">--:--</div>
</div>
</div>
<div class="card">
<h3>🌐 ژبه</h3>
<select>
<option>پښتو</option>
<option>العربية</option>
<option>English</option>
</select>
</div>
<div class="card">
<h3>📖 د قرآن کریم</h3>
<p>قرآن کریم به په راتلونکې نسخه کې اضافه شي.</p>
</div>
<div class="card">
<h3>🧭 قبله</h3>
<p>د قبلې سمت به په راتلونکې نسخه کې اضافه شي.</p>
</div>
</div>
<script>
let latitude=null;
let longitude=null;
function getLocation(){
if(!navigator.geolocation){
alert("ستاسې وسیله Location نه ملاتړ کوي.");
return;
}
document.getElementById("location").innerText="📍 Location معلومېږي...";
navigator.geolocation.getCurrentPosition(
function(position){
latitude=position.coords.latitude;
longitude=position.coords.longitude;
document.getElementById("location").innerText=
"📍 Location معلوم شو";
loadPrayerTimes();
},
function(){
document.getElementById("location").innerText=
"📍 Location اجازه ورنه کړل شوه";
},
{
enableHighAccuracy:true,
timeout:15000,
maximumAge:300000
}
);
}
async function loadPrayerTimes(){
if(latitude===null)return;
const d=new Date();
const day=String(d.getDate()).padStart(2,"0");
const month=String(d.getMonth()+1).padStart(2,"0");
const year=d.getFullYear();
const url=
"https://api.aladhan.com/v1/timings/"+
day+"-"+month+"-"+year+
"?latitude="+latitude+
"&longitude="+longitude+
"&method=3";
try{
const response=await fetch(url);
const json=await response.json();
const t=json.data.timings;
document.getElementById("fajr").innerText=t.Fajr;
document.getElementById("sunrise").innerText=t.Sunrise;
document.getElementById("dhuhr").innerText=t.Dhuhr;
document.getElementById("asr").innerText=t.Asr;
document.getElementById("maghrib").innerText=t.Maghrib;
document.getElementById("isha").innerText=t.Isha;
findNext(t);
}catch(error){
alert("د لمانځه وختونه ترلاسه نه شول.");
}
}
function findNext(t){
const list=[
["فجر",t.Fajr],
["ظهر",t.Dhuhr],
["عصر",t.Asr],
["مغرب",t.Maghrib],
["عشاء",t.Isha]
];
const now=new Date();
for(let i=0;i<list.length;i++){
const parts=list[i][1].split(":");
const prayer=new Date();
prayer.setHours(
Number(parts[0]),
Number(parts[1]),
0,
0
);
if(prayer>now){
document.getElementById("nextPrayer").innerText=list[i][0];
const diff=prayer-now;
const hours=Math.floor(diff/3600000);
const minutes=Math.floor((diff%3600000)/60000);
document.getElementById("countdown").innerText=
hours+" ساعتې "+minutes+" دقیقې";
return;
}
}
document.getElementById("nextPrayer").innerText="فجر";
}
function updateDate(){
document.getElementById("date").innerText=
new Date().toLocaleDateString(
"ps-AF",
{
weekday:"long",
year:"numeric",
month:"long",
day:"numeric"
}
);
}
updateDate();
setInterval(updateDate,60000);
setInterval(function(){
if(latitude!==null){
loadPrayerTimes();
}
},60000);
</script>
</body>
</html>
