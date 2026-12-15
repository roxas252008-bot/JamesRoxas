<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Balangonan National High School Enrollment</title>
<meta name="claude:search" content="A four-step online school enrollment form for Balangonan National High School. Families enter student details, guardian contact, grade and program choices, then review and submit to get an enrollment number. Navy and marigold design with a progress sidebar. Similar to a school admissions or registration portal.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:wght@500;700;800&family=Figtree:wght@400;500;600&display=swap">
<style>
:root{--bg:#eaf0fb;--panel:#14213d;--panel-ink:#e8eefc;--card:#fff;--ink:#14213d;--mute:#5b6784;--line:#d5ddef;--accent:#ffb703;--accent-ink:#14213d;--sky:#7fb5ff;--err:#c62f4b;--ok:#1f9d6b;
box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0b1220;--panel:#111b33;--panel-ink:#e8eefc;--card:#16213b;--ink:#eaf0ff;--mute:#9aa7c7;--line:#2a3a5f;--err:#ff7a93;--ok:#4ad4a0;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0b1220;--panel:#111b33;--panel-ink:#e8eefc;--card:#16213b;--ink:#eaf0ff;--mute:#9aa7c7;--line:#2a3a5f;--err:#ff7a93;--ok:#4ad4a0;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Figtree,system-ui,sans-serif;min-height:100vh}
.shell{display:grid;grid-template-columns:340px 1fr;max-width:1060px;margin:32px auto;border-radius:28px;overflow:hidden;box-shadow:0 30px 80px -30px rgba(20,33,61,.45);background:var(--card)}
aside{background:var(--panel);color:var(--panel-ink);padding:40px 32px;position:relative;overflow:hidden}
aside::after{content:"";position:absolute;right:-70px;bottom:-70px;width:220px;height:220px;border-radius:50%;background:var(--accent);opacity:.95}
aside::before{content:"";position:absolute;right:40px;bottom:90px;width:90px;height:90px;border-radius:50%;border:12px solid var(--sky);opacity:.5}
.brand{font:800 26px/1.1 "Bricolage Grotesque",sans-serif;letter-spacing:-.02em;margin:0 0 6px}
.sub{color:var(--sky);margin:0 0 44px;font-size:15px}
.steps{list-style:none;margin:0;padding:0;position:relative;z-index:1}
.steps li{display:flex;gap:14px;align-items:center;padding:12px 0;color:#9fb0d8;font-weight:500;position:relative}
.steps li:not(:last-child)::after{content:"";position:absolute;left:17px;top:46px;height:22px;width:2px;background:#2d3d66}
.dot{width:36px;height:36px;border-radius:50%;display:grid;place-items:center;border:2px solid #2d3d66;font:700 14px "Bricolage Grotesque";flex:none;transition:.3s}
.steps li.on{color:#fff}.steps li.on .dot{background:var(--accent);border-color:var(--accent);color:var(--accent-ink);transform:scale(1.08)}
.steps li.done .dot{background:var(--ok);border-color:var(--ok);color:#fff}.steps li.done{color:#cfe0ff}
main{padding:44px 48px}
h1{font:800 34px/1.1 "Bricolage Grotesque",sans-serif;letter-spacing:-.03em;margin:0 0 6px}
.lead{color:var(--mute);margin:0 0 28px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:18px}
.full{grid-column:1/-1}
label{display:block;font-weight:600;font-size:14px;margin-bottom:6px}
input,select,textarea{width:100%;padding:13px 14px;border:1.5px solid var(--line);border-radius:12px;background:var(--bg);color:var(--ink);font:inherit;transition:border-color .2s,box-shadow .2s}
input:focus,select:focus,textarea:focus{outline:none;border-color:var(--accent);box-shadow:0 0 0 4px color-mix(in srgb,var(--accent) 35%,transparent)}
.bad input,.bad select{border-color:var(--err)}
.msg{color:var(--err);font-size:13px;margin-top:5px;min-height:0}
.choices{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:12px}
.choice{position:relative}
.choice input{position:absolute;opacity:0;inset:0;cursor:pointer;height:100%}
.choice span{display:block;padding:16px;border:1.5px solid var(--line);border-radius:16px;font-weight:600;background:var(--bg);transition:.2s}
.choice small{display:block;font-weight:400;color:var(--mute);margin-top:2px}
.choice input:checked+span{border-color:var(--accent);background:color-mix(in srgb,var(--accent) 22%,var(--bg));box-shadow:0 0 0 3px color-mix(in srgb,var(--accent) 40%,transparent)}
.choice input:focus-visible+span{outline:3px solid var(--sky);outline-offset:2px}
.nav{display:flex;justify-content:space-between;margin-top:34px;gap:12px}
button{font:700 16px "Bricolage Grotesque",sans-serif;border:0;border-radius:14px;padding:14px 26px;cursor:pointer;transition:transform .15s,background .2s}
button:active{transform:scale(.97)}
.pri{background:var(--accent);color:var(--accent-ink)}.pri:hover{background:#ffc43d}
.ghost{background:transparent;color:var(--mute);border:1.5px solid var(--line)}
button:focus-visible{outline:3px solid var(--sky);outline-offset:2px}
.review{display:grid;gap:14px}
.rv{border:1.5px solid var(--line);border-radius:16px;padding:16px 18px}
.rv h3{margin:0 0 8px;font:700 16px "Bricolage Grotesque"}
.rv dl{display:grid;grid-template-columns:130px 1fr;gap:4px 12px;margin:0;font-size:15px}
.rv dt{color:var(--mute)}.rv dd{margin:0;font-weight:500}
.check{display:flex;gap:10px;align-items:flex-start;margin-top:18px;font-weight:500}
.check input{width:20px;height:20px;margin-top:2px;accent-color:var(--accent)}
.done{text-align:center;padding:30px 0}
.badge{width:88px;height:88px;border-radius:50%;background:var(--ok);color:#fff;display:grid;place-items:center;font-size:44px;margin:0 auto 22px;animation:pop .5s cubic-bezier(.2,1.6,.4,1)}
.num{display:inline-block;margin:16px 0;padding:12px 24px;border-radius:14px;background:var(--accent);color:var(--accent-ink);font:800 26px "Bricolage Grotesque";letter-spacing:.04em}
@keyframes pop{from{transform:scale(0)}to{transform:scale(1)}}
@media (max-width:820px){.shell{grid-template-columns:1fr;margin:0;border-radius:0}aside{padding:24px 22px}.sub{margin-bottom:18px}.steps{display:flex;gap:6px;overflow-x:auto}.steps li{flex-direction:column;gap:4px;font-size:12px;flex:1;padding:4px;text-align:center}.steps li::after{display:none}.dot{width:32px;height:32px}aside::after,aside::before{display:none}main{padding:28px 20px}.grid{grid-template-columns:1fr}h1{font-size:28px}.rv dl{grid-template-columns:105px 1fr}}
@media (prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>
<div class="shell">
  <aside>
    <p class="brand">BALANGONAN NATIONAL HIGH SCHOOL</p>
    <p class="sub">Enrollment for the 2027–28 school year</p>
    <ol class="steps" id="steps"></ol>
  </aside>
  <main id="main"></main>
</div>
<script>
const S=["Student","Guardian","Program","Review"];
const d={gender:"",grade:"",track:"ICT",bus:"No"};
let step=0,errs={};
const grades=["Kindergarten","Grade 1","Grade 2","Grade 3","Grade 4","Grade 5","Grade 6","Grade 7","Grade 8","Grade 9","Grade 10","Grade 11","Grade 12"];
const tracks=[["ICT","Information and Communications Technology"],["ABM","Accountancy, Business and Management"],["SMAW","Shielded Metal Arc Welding"],["HE","Home Economics"],["HUMSS","Humanities and Social Sciences"]];
const req={0:["first","last","dob","grade"],1:["gname","rel","email","phone"],2:[],3:[]};
const esc=s=>String(s??"").replace(/[&<>"]/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
function f(id,label,type="text",extra=""){const e=errs[id];return `<div class="${e?"bad":""}"><label for="${id}">${label}</label><input id="${id}" type="${type}" value="${esc(d[id])}" ${extra} oninput="d.${id}=this.value">${e?`<div class="msg">${e}</div>`:""}</div>`}
function sel(id,label,opts){const e=errs[id];return `<div class="${e?"bad":""}"><label for="${id}">${label}</label><select id="${id}" onchange="d.${id}=this.value"><option value="">Select…</option>${opts.map(o=>`<option ${d[id]===o?"selected":""}>${o}</option>`).join("")}</select>${e?`<div class="msg">${e}</div>`:""}</div>`}
function validate(){errs={};(req[step]||[]).forEach(k=>{if(!String(d[k]||"").trim())errs[k]="Please fill this in."});
 if(step==1){if(d.email&&!/^\S+@\S+\.\S+$/.test(d.email))errs.email="Enter an email like name@example.com.";if(d.phone&&d.phone.replace(/\D/g,"").length<7)errs.phone="Enter a phone number with at least 7 digits."}
 if(step==0&&d.dob&&new Date(d.dob)>new Date())errs.dob="Birth date can't be in the future.";
 if(step==3&&!d.agree)errs.agree="Confirm the details are correct to submit.";
 return !Object.keys(errs).length}
function body(){
 if(step==0)return `<h1>Tell us about the student</h1><p class="lead">Use the name on the birth certificate.</p><div class="grid">${f("first","First name")}${f("last","Last name")}${f("dob","Date of birth","date")}${sel("gender","Gender (optional)",["Female","Male","Non-binary","Prefer not to say"]).replace("Select…","Skip")}<div class="full">${sel("grade","Grade applying for",grades)}</div></div>`;
 if(step==1)return `<h1>Who should we contact?</h1><p class="lead">We'll send the enrollment confirmation here.</p><div class="grid">${f("gname","Guardian full name")}${sel("rel","Relationship",["Mother","Father","Legal guardian","Other"])}${f("email","Email","email",'autocomplete="email"')}${f("phone","Phone","tel",'autocomplete="tel"')}<div class="full">${f("addr","Home address (optional)")}</div></div>`;
 if(step==2)return `<h1>Choose a program</h1><p class="lead">Pick the focus that fits your child. You can change it in the first term.</p><div class="choices">${tracks.map(([t,s])=>`<label class="choice"><input type="radio" name="track" value="${t}" ${d.track==t?"checked":""} onchange="d.track=this.value"><span>${t}<small>${s}</small></span></label>`).join("")}</div><h3 style="margin:28px 0 10px;font-family:'Bricolage Grotesque'">School bus</h3><div class="choices">${["No","Yes"].map(v=>`<label class="choice"><input type="radio" name="bus" value="${v}" ${d.bus==v?"checked":""} onchange="d.bus=this.value"><span>${v=="Yes"?"Needs a bus seat":"No bus needed"}</span></label>`).join("")}</div><div style="margin-top:22px"><label for="notes">Allergies or learning needs (optional)</label><textarea id="notes" rows="3" oninput="d.notes=this.value">${esc(d.notes)}</textarea></div>`;
 const row=(a,b)=>`<dt>${a}</dt><dd>${esc(b)||"—"}</dd>`;
 return `<h1>Check and submit</h1><p class="lead">Review everything before you send it.</p><div class="review"><div class="rv"><h3>Student</h3><dl>${row("Name",d.first+" "+d.last)}${row("Born",d.dob)}${row("Grade",d.grade)}</dl></div><div class="rv"><h3>Guardian</h3><dl>${row("Name",d.gname+" ("+d.rel+")")}${row("Email",d.email)}${row("Phone",d.phone)}</dl></div><div class="rv"><h3>Program</h3><dl>${row("Focus",d.track)}${row("Bus",d.bus)}${row("Notes",d.notes)}</dl></div></div><label class="check ${errs.agree?"bad":""}"><input type="checkbox" ${d.agree?"checked":""} onchange="d.agree=this.checked">I confirm these details are correct.</label>${errs.agree?`<div class="msg">${errs.agree}</div>`:""}`}
function render(){
 document.getElementById("steps").innerHTML=S.map((s,i)=>`<li class="${i==step?"on":i<step?"done":""}"><span class="dot">${i<step?"✓":i+1}</span>${s}</li>`).join("");
 document.getElementById("main").innerHTML=body()+`<div class="nav"><button class="ghost" onclick="go(-1)" ${step?"":"style='visibility:hidden'"}>Back</button><button class="pri" onclick="go(1)">${step==3?"Submit enrollment":"Continue"}</button></div>`;
 window.scrollTo({top:0})}
function go(n){if(n>0&&!validate()){render();const b=document.querySelector(".bad input,.bad select");b&&b.focus();return}
 errs={};if(n>0&&step==3)return finish();step+=n;render()}
function finish(){const id="BNHS-27-"+Math.floor(1000+Math.random()*9000);
 document.getElementById("steps").innerHTML=S.map(s=>`<li class="done"><span class="dot">✓</span>${s}</li>`).join("");
 document.getElementById("main").innerHTML=`<div class="done"><div class="badge">✓</div><h1>You're enrolled, ${esc(d.first)}!</h1><p class="lead">We sent a confirmation to ${esc(d.email)}.<br>Keep this number for orientation day.</p><div class="num">${id}</div><p class="lead">${esc(d.grade)} · ${esc(d.track)} program</p><button class="ghost" onclick="location.reload()">Enroll another student</button></div>`}
render();
</script>
</body>
</html>
