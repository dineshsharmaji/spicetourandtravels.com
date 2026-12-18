<!doctype html>
<html lang="hi">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#123b35">
<title>Spice Tour & Travels – Payment Tracker</title>
<style>
:root{--green:#176b52;--dark:#123b35;--bg:#f3f6f5;--red:#b42318;--amber:#a15c00;--line:#dce5e1}
*{box-sizing:border-box}body{margin:0;font-family:Arial,"Noto Sans Devanagari",sans-serif;background:var(--bg);color:#172b26}
header{background:var(--dark);color:#fff;padding:20px 16px}header h1{font-size:21px;margin:0 0 6px}header p{margin:0;color:#cce3db;font-size:13px}
main{max-width:1100px;margin:auto;padding:16px}
.stats{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin:0 0 16px}
.stat,.panel{background:#fff;border:1px solid var(--line);border-radius:13px;padding:14px}
.stat small{color:#61746d}.stat strong{display:block;font-size:21px;margin-top:7px}
.toolbar{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin-bottom:12px}
input,select,button{font:inherit;border:1px solid #cbd8d2;border-radius:8px;padding:10px;background:#fff;color:#172b26}
input,select{min-width:0}button{cursor:pointer;background:var(--green);color:white;border:0;font-weight:600}
button.secondary{background:#e8efec;color:#183b31;border:1px solid var(--line)}
button.danger{background:#fff0ef;color:var(--red);border:1px solid #f2c5c1}
#search{flex:1;min-width:170px}.month{font-weight:600}
table{width:100%;border-collapse:collapse;font-size:13px}th,td{padding:10px 8px;border-bottom:1px solid var(--line);text-align:left;vertical-align:middle}th{background:#f7faf8;color:#52665e;white-space:nowrap}
.table-wrap{overflow-x:auto;border:1px solid var(--line);border-radius:10px}
.badge{display:inline-block;padding:5px 8px;border-radius:30px;font-size:11px;font-weight:bold;white-space:nowrap}
.paid{background:#dcfce7;color:#166534}.partial{background:#fef3c7;color:#92400e}.pending{background:#fee2e2;color:#991b1b}.notupdated{background:#e5edf7;color:#25496b}
.actions{display:flex;gap:6px;flex-wrap:wrap}.actions button{padding:7px 9px;font-size:12px}
.note{font-size:12px;color:#60736c;line-height:1.5;margin-top:12px}
dialog{border:0;border-radius:14px;padding:0;width:min(520px,calc(100% - 24px));box-shadow:0 18px 60px #0003}
dialog::backdrop{background:#10231dcc}.modal{padding:18px}.modal h2{margin:0 0 14px;font-size:19px}.fields{display:grid;grid-template-columns:1fr 1fr;gap:10px}.fields label{font-size:12px;color:#60736c}.fields input,.fields select{display:block;width:100%;margin-top:5px}.modal-actions{display:flex;justify-content:flex-end;gap:8px;margin-top:16px}
@media(max-width:720px){.stats{grid-template-columns:repeat(2,1fr)}main{padding:11px}.stat{padding:11px}.stat strong{font-size:18px}header{padding:17px 13px}}
@media(max-width:420px){.fields{grid-template-columns:1fr}}
</style>
</head>
<body>
<header><h1>Spice Tour & Travels</h1><p>Monthly Vehicle Rent & Security Payment Tracker</p></header>
<main>
  <div class="stats">
    <div class="stat"><small>कुल गाड़ियां</small><strong id="totalVehicles">30</strong></div>
    <div class="stat"><small>इस महीने प्राप्त</small><strong id="received">₹0</strong></div>
    <div class="stat"><small>इस महीने बकाया</small><strong id="pending">₹0</strong></div>
    <div class="stat"><small>सिक्योरिटी जमा</small><strong id="deposits">₹0</strong></div>
  </div>
  <section class="panel">
    <div class="toolbar">
      <label class="month">महीना: <input type="month" id="month"></label>
      <input id="search" placeholder="गाड़ी / Owner / Driver खोजें">
      <select id="statusFilter"><option value="ALL">सभी स्टेटस</option><option>PAID</option><option>PARTIAL</option><option>PENDING</option></select>
      <button class="secondary" id="export">CSV डाउनलोड</button>
    </div>
    <div class="table-wrap">
      <table><thead><tr><th>गाड़ी / प्रकार</th><th>Owner / Driver</th><th>सिक्योरिटी</th><th>किराया</th><th>प्राप्त</th><th>बकाया</th><th>स्टेटस</th><th>अपडेट</th></tr></thead>
      <tbody id="rows"></tbody></table>
    </div>
    <p class="note">शुरुआती मासिक किराया ₹10,000 है। किसी गाड़ी का किराया कम या ज्यादा करने के लिए उसी पंक्ति में “किराया बदलें” दबाएँ। बदला हुआ किराया इसी ब्राउज़र में सेव रहेगा। भुगतान अपडेट करने के लिए “पेमेंट अपडेट” दबाएँ। ₹5,000 प्राप्त होने पर शेष रकम बकाया और PARTIAL दिखेगा। पूरा भुगतान होने पर PAID हरा हो जाएगा।</p>
    <p class="note"><b>महत्वपूर्ण:</b> यह HTML ट्रैकर इस ब्राउज़र/डिवाइस में डेटा सेव करता है। मोबाइल और लैपटॉप के बीच अपने-आप सिंक नहीं होगा। ब्राउज़र का डेटा साफ करने से पहले CSV डाउनलोड करके बैकअप रखें।</p>
  </section>
</main>
<dialog id="paymentDialog">
<form method="dialog" class="modal" id="paymentForm">
<h2>मासिक पेमेंट अपडेट</h2>
<div id="vehicleTitle" class="note" style="margin:0 0 12px"></div>
<div class="fields">
<label>इस महीने अब तक कुल प्राप्त (₹)<input id="amount" type="number" min="0" step="1" required></label>
<label>पेमेंट तारीख<input id="date" type="date"></label>
<label>पेमेंट माध्यम<select id="mode"><option value="">चुनें</option><option>Cash</option><option>UPI</option><option>Bank Transfer</option><option>Other</option></select></label>
<label>फॉलोअप / नोट<input id="remarks" type="text" placeholder="जैसे 5,000 बाकी"></label>
</div>
<div class="note">यहाँ हर बार कुल प्राप्त रकम लिखें, केवल नई किस्त नहीं। उदाहरण: पहले ₹5,000 और बाद में ₹3,000 आए, तो कुल प्राप्त ₹8,000 लिखें। हर गाड़ी का किराया टेबल में “किराया बदलें” से अलग-अलग घटा-बढ़ा सकते हैं।</div>
<div class="modal-actions"><button type="button" class="secondary" id="cancel">रद्द करें</button><button type="submit">सेव करें</button></div>
</form></dialog>
<script>
const vehicles = [
["UK 04 TB 8497","Innova Crysta","Deepak","9927355918","Deepak Joshi","9927355918",25000],
["UK 04 TB 0194","Swift Dzire","Himanshu Bhatt","7351437518","Himanshu Bhatt","7351437518",null],
["UK 04 TB 5941","Kia Carens","Himanshu Bhatt","7351437518","Himanshu Bhatt","7351437518",null],
["UK 04 TB 2432","Swift Dzire","Hukum Singh","9760995928","Hukum Singh","9760995928",35000],
["UK 04 TB 7737","Swift Dzire","Ishwar Singh Rawat","","Ishwar Singh Rawat","9315162127",50000],
["UK 04 TB 5837","Innova Crysta","Sanjay","8193026385","Ishwar Singh Rawat","9315162127",50000],
["UK 04 TB 3937","Ertiga","Ishwar Singh Rawat","","Ishwar Singh Rawat","9315162127",50000],
["UK 04 TC 2019","Swift Dzire","Jagat Singh (Chacha)","9718252678","Jagat Singh (Chacha)","9718252678",50000],
["UK 06 TA 5978","Swift Dzire","Jeevan Singh","7078296198","Jeevan Singh","7078296198",50000],
["UK 06 TA 6107","Swift Dzire","Jibraeel Ansari","9690406396","Jibraeel Ansari","9690406396",50000],
["UK 04 TB 5497","Ertiga","Manoj Rautela","8958172291","Mannu Rautela","8958172291",50000],
["UK 03 TB 1901","Swift Dzire","Prakash Mahar","9897463733","Prakash Mehar","9897463733",35000],
["UK 04 TB 3278","Ertiga","Rajendra Negi","9758534334","Rajendra Negi","9758534334",50000],
["UK 04 TB 3388","Rumion","Rajinesh Choudhaury","9411726664","Rajinesh Choudhaury","9411726664",50000],
["UK 04 TB 8888","Innova Hycross","Rajinesh Choudhaury","9411726664","Rajinesh Choudhaury","9411726664",null],
["UK 04 TC 4488","MG Windsor EV","Rajinesh Choudhaury","9411726664","Rajinesh Choudhaury","9411726664",null],
["UK 04 TC 2288","Swift Dzire","Vicky Thapa","7819993949","Vicky Thapa","7819993949",38000],
["UK 04 TB 2288","Ertiga","Vicky Thapa","7819993949","Vicky Thapa","7819993949",null],
["UK 06 TA 5058","Innova","Amit","9084945928","Sandeep Kumar Bhatt","9759063194",null],
["UK 04 TB 7042","Swift Dzire","Vinesh Thappa","7302147233","Sandeep Kumar Bhatt","9759063194",null],
["UK 04 TB 7646","Innova Crysta","Yogesh Suyal","6398652151","Sandeep Kumar Bhatt","9759063194",null],
["UK 01 TA 2865","Swift Dzire","Kailash Joshi","","Sandeep Kumar Bhatt","9759063194",null],
["UK 04 TB 6769","Kia Carens","Suraj Bhatt","9012774845","Suraj Bhatt","9012774845",null],
["UK 04 TB 0977","Innova Crysta","Tara Singh","7248810977","Tara Singh","7248810977",50000],
["UK 04 TC 7707","Rumion","Tara Singh","7248810977","Tara Singh","7248810977",50000],
["UK 04 TB 8383","Ertiga","Mahendra Singh Negi","9627645107","Mahendra Singh Negi","9627645107",50000],
["UK 04 TB 7590","Ertiga","Vijay Singh","8449547997","Vijay Singh","8449547997",50000],
["UK 04 TA 9809","Hyundai Creta","Vimal Gururani","9412038348","Vimal Gururani","9412038348",65000],
["UK 04 TB 9561","Hyundai Aura","Gopal Tiwari","9897041129","Gopal Tiwari","9897041129",null],
["UK 04 TB 9470","Ertiga","Basant Bhatt","","","",null]
];
const RENT=10000, key=(m,i)=>`spicepay_${m}_${i}`, rentKey=i=>`spicepay_rent_${i}`;
function rentFor(i){const n=Number(localStorage.getItem(rentKey(i)));return Number.isFinite(n)&&n>=0?n:RENT;}
const fmt=n=>"₹"+Number(n||0).toLocaleString("en-IN");
const monthInput=document.getElementById("month");
const now=new Date(); monthInput.value=`${now.getFullYear()}-${String(now.getMonth()+1).padStart(2,"0")}`;
let activeIndex=null;
function record(i){try{return JSON.parse(localStorage.getItem(key(monthInput.value,i)))||{amount:0,date:"",mode:"",remarks:""}}catch(e){return {amount:0}}}
function state(i){const x=record(i),a=Math.max(0,Number(x.amount)||0),rent=rentFor(i),due=Math.max(0,rent-a);return {x,a,rent,due,status:a>=rent?"PAID":a>0?"PARTIAL":"PENDING"}}
function render(){
 let received=0,pending=0;const q=document.getElementById("search").value.toLowerCase(),f=document.getElementById("statusFilter").value;
 const rows=vehicles.map((v,i)=>{const s=state(i);received+=Math.min(s.a,RENT);pending+=s.due;return {v,i,s}}).filter(o=>(f==="ALL"||o.s.status===f)&&o.v.join(" ").toLowerCase().includes(q));
 document.getElementById("totalVehicles").textContent=vehicles.length;
 document.getElementById("received").textContent=fmt(received);
 document.getElementById("pending").textContent=fmt(pending);
 document.getElementById("deposits").textContent=fmt(vehicles.reduce((a,v)=>a+(v[6]||0),0));
 document.getElementById("rows").innerHTML=rows.map(({v,i,s})=>`<tr><td><b>${v[0]}</b><br><small>${v[1]}</small></td><td><b>${v[4]||"Owner नाम बाकी"}</b><br><small>Driver: ${v[2]}</small></td><td>${v[6]?fmt(v[6]):"—"}</td><td><b>${fmt(rentFor(i))}</b><br><button class="secondary" style="padding:5px 7px;font-size:11px;margin-top:4px" onclick="editRent(${i})">किराया बदलें</button></td><td>${fmt(s.a)}</td><td><b>${fmt(s.due)}</b></td><td><span class="badge ${s.status.toLowerCase()}">${s.status}</span></td><td><div class="actions"><button onclick="editPayment(${i})">पेमेंट अपडेट</button></div></td></tr>`).join("");
}
window.editRent=function(i){const v=vehicles[i],old=rentFor(i);const answer=prompt(`${v[0]} के लिए नया मासिक किराया दर्ज करें (₹):`,String(old));if(answer===null)return;const n=Number(answer);if(!Number.isFinite(n)||n<0||answer.trim()===""){alert("कृपया सही किराया दर्ज करें।");return;}localStorage.setItem(rentKey(i),String(n));render()};
window.editPayment=function(i){activeIndex=i;const v=vehicles[i],s=state(i);document.getElementById("vehicleTitle").textContent=`${v[0]} · Owner: ${v[4]||"नाम उपलब्ध नहीं"} · Driver: ${v[2]} · Rent: ${fmt(s.rent)}`;document.getElementById("amount").value=s.a||"";document.getElementById("date").value=s.x.date||"";document.getElementById("mode").value=s.x.mode||"";document.getElementById("remarks").value=s.x.remarks||"";document.getElementById("paymentDialog").showModal()};
document.getElementById("paymentForm").addEventListener("submit",e=>{e.preventDefault();if(activeIndex===null)return;const amount=Number(document.getElementById("amount").value);if(amount<0)return;localStorage.setItem(key(monthInput.value,activeIndex),JSON.stringify({amount,date:document.getElementById("date").value,mode:document.getElementById("mode").value,remarks:document.getElementById("remarks").value}));document.getElementById("paymentDialog").close();render()});
document.getElementById("cancel").onclick=()=>document.getElementById("paymentDialog").close();
monthInput.onchange=render;document.getElementById("search").oninput=render;document.getElementById("statusFilter").onchange=render;
document.getElementById("export").onclick=()=>{const m=monthInput.value,lines=[["Month","Vehicle No","Vehicle Type","Owner","Driver","Security Deposit","Monthly Rent","Received","Pending","Status","Payment Date","Mode","Notes"],...vehicles.map((v,i)=>{const s=state(i);return [m,v[0],v[1],v[4],v[2],v[6]||"",s.rent,s.a,s.due,s.status,s.x.date||"",s.x.mode||"",s.x.remarks||""]})];const csv=lines.map(row=>row.map(x=>`"${String(x??"").replace(/"/g,'""')}"`).join(",")).join("\r\n");const blob=new Blob(["\ufeff"+csv],{type:"text/csv;charset=utf-8"}),url=URL.createObjectURL(blob),a=document.createElement("a");a.href=url;a.download=`Spice_Payment_${m}.csv`;a.click();URL.revokeObjectURL(url)};
render();
</script>
</body></html>
