<!DOCTYPE html>
<html lang="mn">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>TOP SPIN</title>
<style>
body{background:#111318;color:white;font-family:Arial;padding:15px}
main{max-width:600px;margin:auto}
h1{text-align:center;color:#ff7138}
.panel{background:#20232b;padding:18px;border-radius:15px;margin:15px 0}
input,select{width:100%;padding:13px;margin:8px 0;box-sizing:border-box;border-radius:9px}
.grid,.slots{display:grid;grid-template-columns:repeat(3,1fr);gap:9px}
button{padding:16px 5px;border-radius:10px;background:#303540;color:white;border:1px solid #555}
button.selected{background:#ff7138;color:black;border:2px solid white}
.primary{width:100%;background:#ff7138;color:black;font-weight:bold}
#price{color:#ff7138;font-size:24px}
</style>
</head>
<body>
<main>
<h1>TOP SPIN</h1>
<p style="text-align:center">TABLE TENNIS CLUB</p>

<div class="panel">
<h2>Өдөр сонгох</h2>
<input type="date" id="date">

<h2>Тоглох хугацаа</h2>
<select id="duration">
<option value="1">1 цаг</option>
<option value="2">2 цаг</option>
<option value="3">3 цаг</option>
</select>

<h2>Эхлэх цаг</h2>
<div class="slots" id="slots"></div>

<h2>Ширээ сонгох</h2>
<div class="grid" id="tables">
<button data-n="1">Ширээ 1</button>
<button data-n="2">Ширээ 2</button>
<button data-n="3">Ширээ 3</button>
<button data-n="4">Ширээ 4</button>
<button data-n="5">Ширээ 5</button>
<button data-n="6">Ширээ 6</button>
</div>

<h3>Сонгосон ширээ: <span id="count">0</span></h3>
<h3>Нийт үнэ:</h3>
<div id="price">0₮</div>

<h2>Утасны дугаар</h2>
<input id="phone" placeholder="Утасны дугаар">

<h2>Төлбөр</h2>
<select id="payment">
<option>Банкны шилжүүлэг</option>
<option>Бэлнээр</option>
</select>

<button class="primary" id="submit">Захиалга турших</button>
<p id="message"></p>
</div>
</main>

<script>
const $=id=>document.getElementById(id);
let selected=new Set();
let time="";
const pad=n=>String(n).padStart(2,"0");

function update(){
 let h=Number($("duration").value);
 $("count").textContent=selected.size;
 $("price").textContent=(selected.size*h*20000).toLocaleString()+"₮";
 document.querySelectorAll("#tables button").forEach(b=>{
 b.classList.toggle("selected",selected.has(Number(b.dataset.n)));
 });
}

document.querySelectorAll("#tables button").forEach(b=>{
 b.onclick=()=>{
 let n=Number(b.dataset.n);
 selected.has(n)?selected.delete(n):selected.add(n);
 update();
 };
});

function makeSlots(){
 let date=$("date").value;
 let area=$("slots");
 area.innerHTML="";
 time="";
 if(!date)return;

 let day=new Date(date+"T12:00:00").getDay();
 let start=day===6?13:day===0?12:10;
 let duration=Number($("duration").value);

 for(let h=start;h+duration<=20;h++){
 let b=document.createElement("button");
 b.textContent=pad(h)+":00";
 b.onclick=()=>{
 time=b.textContent;
 area.querySelectorAll("button").forEach(x=>x.classList.remove("selected"));
 b.classList.add("selected");
 };
 area.appendChild(b);
 }
}

$("date").addEventListener("change",makeSlots);
$("duration").addEventListener("change",()=>{
 makeSlots();
 update();
});

$("submit").onclick=()=>{
 if(!time||selected.size===0||!$("phone").value.trim()){
 $("message").textContent="Өдөр, цаг, ширээ, утсаа бөглөнө үү.";
 return;
 }
 let h=Number($("duration").value);
 $("message").textContent="Туршилтын хүсэлт: "+time+" эхлэх, "+h+" цаг, "+selected.size+" ширээ. Нийт "+(selected.size*h*20000).toLocaleString()+"₮.";
};

let today=new Date();
$("date").min=today.getFullYear()+"-"+pad(today.getMonth()+1)+"-"+pad(today.getDate());
$("date").value=$("date").min;
makeSlots();
update();
</script>
</body>
</html>
