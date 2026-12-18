
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RESUMIND AI - Smart Resume Analyzer</title>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap');

*{margin:0;padding:0;box-sizing:border-box}

body{
font-family:Inter,sans-serif;
background:#080c19;
color:white;
min-height:100vh;
}

.navbar{
padding:22px 8%;
display:flex;
justify-content:space-between;
align-items:center;
border-bottom:1px solid #263148;
}

.logo{font-size:23px;font-weight:800}
.logo span{color:#a78bfa}
.status{font-size:10px;color:#86efac}

.hero{text-align:center;padding:70px 20px 45px}
.tag{
display:inline-block;
padding:9px 17px;
border:1px solid #59438c;
border-radius:30px;
color:#c4b5fd;
font-size:11px;
letter-spacing:2px;
margin-bottom:22px;
}

.hero h1{font-size:clamp(35px,6vw,60px);line-height:1.2}
.hero h1 span{
background:linear-gradient(90deg,#b794ff,#60a5fa);
background-clip:text;
-webkit-background-clip:text;
color:transparent;
}

.hero p{
max-width:600px;
margin:20px auto;
color:#9baac4;
font-size:14px;
line-height:1.8;
}

.container{max-width:820px;margin:auto;padding:0 20px 80px}

.panel,.report{
background:#111a2e;
border:1px solid #293650;
border-radius:18px;
padding:28px;
margin-bottom:20px;
}

.heading{margin-bottom:25px}
.heading small{color:#a78bfa;letter-spacing:2px;font-weight:bold}
.heading h2{font-size:25px;margin:12px 0}
.heading p,.report p{font-size:12px;color:#9baac4;line-height:1.7}

.upload{
border:2px dashed #6552a3;
background:#191832;
border-radius:15px;
padding:40px 15px;
text-align:center;
cursor:pointer;
transition:.3s;
}
.upload:hover{background:#252044;border-color:#b69aff}
.upload .icon{font-size:40px;margin-bottom:15px}
.upload h3{font-size:17px;margin-bottom:8px}
.upload p,.upload small{color:#9baac4;font-size:12px;line-height:2}
#resumeFile{display:none}
#fileInfo{color:#86efac;font-size:12px;margin-top:12px}

.field{margin-top:25px}
.field label{
display:block;
font-size:11px;
font-weight:bold;
letter-spacing:1px;
color:#c4cde0;
margin-bottom:12px;
}

select,textarea{
width:100%;
padding:15px;
border:1px solid #364663;
border-radius:10px;
background:#0b1427;
color:white;
font:inherit;
font-size:13px;
outline:none;
}
textarea{height:115px;resize:vertical}
select:focus,textarea:focus{border-color:#a78bfa}

button{
width:100%;
padding:16px;
border-radius:10px;
font-weight:700;
font-size:14px;
cursor:pointer;
margin-top:23px;
transition:.3s;
}

.primary{
border:none;
background:linear-gradient(90deg,#8056dc,#526fed);
color:white;
}
.primary:hover{transform:translateY(-3px);box-shadow:0 8px 25px #8056dc50}
button:disabled{opacity:.5;cursor:not-allowed}

.secondary{
background:transparent;
border:1px solid #66529f;
color:#c4b5fd;
margin-top:10px;
}

.privacy{text-align:center;color:#8997af;font-size:11px;margin-top:15px}

.loading{text-align:center;padding:30px}
.spinner{
width:38px;height:38px;
border:3px solid #39315f;
border-top-color:#a78bfa;
border-radius:50%;
margin:auto;
animation:spin 1s linear infinite;
}
@keyframes spin{to{transform:rotate(360deg)}}
.hidden{display:none!important}

.results{margin-top:45px;animation:show .5s ease}
@keyframes show{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:translateY(0)}}

.result-heading{margin-bottom:22px}
.result-heading small{color:#a78bfa;letter-spacing:2px}
.result-heading h2{margin:12px 0;font-size:25px}

.score{
display:flex;
align-items:center;
gap:30px;
padding:30px;
background:linear-gradient(120deg,#261b4a,#172c4c);
border:1px solid #514181;
border-radius:18px;
}

.circle{
width:150px;height:150px;min-width:150px;
border-radius:50%;
display:grid;
place-items:center;
background:conic-gradient(#a78bfa 0%,#35415c 0%);
position:relative;
}
.circle:before{
content:"";
position:absolute;
inset:11px;
background:#171d39;
border-radius:50%;
}
.circle div{position:relative;text-align:center}
.circle h2{font-size:36px}
.circle small{font-size:10px;color:#c4b5fd}

.score-info h3{font-size:20px}
.score-info p{font-size:12px;color:#c0cbe0;line-height:1.8;margin-top:12px}

.stats{
display:grid;
grid-template-columns:repeat(3,1fr);
gap:12px;
margin:18px 0;
}

.stat{
background:#111a2e;
border:1px solid #293650;
border-radius:13px;
padding:20px 5px;
text-align:center;
}
.stat span{color:#a78bfa;font-size:22px}
.stat h3{font-size:26px;margin:8px}
.stat p{color:#9baac4;font-size:10px}

.report h3{font-size:16px;margin-bottom:12px}
.skills{display:flex;flex-wrap:wrap;gap:8px;margin-top:15px}
.skill{padding:8px 12px;border-radius:30px;font-size:11px}
.good{background:#123a2d;color:#86efac;border:1px solid #286b4c}
.bad{background:#3c202d;color:#fda4af;border:1px solid #73384b}

.suggestion{
background:#1b2038;
border-left:3px solid #a78bfa;
padding:13px;
margin-top:10px;
border-radius:5px;
font-size:12px;
line-height:1.7;
color:#cbd5e1;
}

.quality-row{margin:16px 0}
.quality-top{display:flex;justify-content:space-between;font-size:12px;margin-bottom:8px}
.bar{height:8px;background:#303c55;border-radius:20px;overflow:hidden}
.fill{height:100%;background:linear-gradient(90deg,#8b5cf6,#60a5fa)}

.disclaimer{text-align:center;color:#8997af;font-size:10px;line-height:1.8;margin-top:18px}

footer{
border-top:1px solid #263148;
text-align:center;
padding:35px;
color:#9baac4;
font-size:12px;
line-height:2;
}

@media(max-width:600px){
.navbar{padding:20px 5%}
.status{font-size:8px}
.panel,.report{padding:20px}
.score{flex-direction:column;text-align:center}
.stats{gap:7px}
.stat{padding:15px 3px}
.stat p{font-size:9px}
}
</style>
</head>

<body>

<nav class="navbar">
<div class="logo">✦ RESUMIND <span>AI</span></div>
<div class="status">● AI ENGINE ONLINE</div>
</nav>

<section class="hero">
<div class="tag">SMART CAREER INTELLIGENCE</div>
<h1>Unlock Your Career<br><span>Potential With AI.</span></h1>
<p>Upload your resume. Select your dream job. Discover your skill compatibility and get personalized career insights.</p>
</section>

<main class="container">

<section class="panel">
<div class="heading">
<small>01 — RESUME ANALYSIS</small>
<h2>Start Your Analysis</h2>
<p>Upload your PDF resume and choose your target career.</p>
</div>

<label class="upload" id="dropZone">
<div class="icon">📄</div>
<h3>Upload Your Resume</h3>
<p>Drag & drop your PDF or click to browse</p>
<small>PDF format · Maximum 5 MB</small>
<input type="file" id="resumeFile" accept=".pdf">
</label>

<div id="fileInfo"></div>

<div class="field">
<label>SELECT YOUR TARGET DOMAIN</label>
<select id="jobRole">
<option value="">Choose your career domain</option>
<option>Python Developer</option>
<option>Java Developer</option>
<option>Web Developer</option>
<option>Frontend Developer</option>
<option>Backend Developer</option>
<option>Full Stack Developer</option>
<option>Data Analyst</option>
<option>Software Developer</option>
<option>Machine Learning Engineer</option>
<option>UI UX Designer</option>
</select>
</div>

<div class="field">
<label>JOB DESCRIPTION (OPTIONAL)</label>
<textarea id="jobDescription" placeholder="Paste the job description here..."></textarea>
</div>

<button class="primary" id="analyzeBtn">✦ Analyze My Resume →</button>
<p class="privacy">🔒 Your resume is processed locally in your browser.</p>

<div id="loading" class="loading hidden">
<div class="spinner"></div>
<p style="margin-top:15px;color:#c4b5fd">Analyzing your resume...</p>
</div>
</section>

<section id="results" class="results hidden">
<div class="result-heading">
<small>02 — ANALYSIS COMPLETE</small>
<h2>Your Career Intelligence Report</h2>
<p id="roleName"></p>
</div>

<div class="score">
<div class="circle" id="scoreCircle">
<div><h2 id="matchScore">0%</h2><small>JOB MATCH</small></div>
</div>
<div class="score-info">
<h3 id="matchTitle"></h3>
<p id="matchMessage"></p>
</div>
</div>

<div class="stats">
<div class="stat"><span>✓</span><h3 id="matchedCount">0</h3><p>Matched Skills</p></div>
<div class="stat"><span>＋</span><h3 id="missingCount">0</h3><p>Missing Skills</p></div>
<div class="stat"><span>✧</span><h3 id="atsScore">0%</h3><p>ATS Quality</p></div>
</div>

<div class="report">
<h3>✓ Matched Skills</h3>
<p>Skills detected in your resume.</p>
<div id="matchedSkills" class="skills"></div>
</div>

<div class="report">
<h3>＋ Skills To Improve</h3>
<p>Skills not detected in your resume.</p>
<div id="missingSkills" class="skills"></div>
</div>

<div class="report">
<h3>📊 Resume Quality Analysis</h3>
<div id="qualityBreakdown"></div>
</div>

<div class="report">
<h3>✦ Career Recommendations</h3>
<div id="suggestions"></div>
</div>

<button class="primary" id="downloadBtn">↓ Download Analysis Report</button>
<button class="secondary" id="resetBtn">↻ Analyze Another Resume</button>

<p class="disclaimer">This is a rule-based estimate, not a real employer decision or guaranteed job score. Scanned image PDFs are not supported in this version.</p>
</section>

</main>

<footer>
<div class="logo">✦ RESUMIND <span>AI</span></div>
<p>Building Smarter Career Opportunities.</p>
<small>© 2026 RESUMIND AI. All Rights Reserved.</small>
</footer>

<script>
pdfjsLib.GlobalWorkerOptions.workerSrc =
"https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

const $ = id => document.getElementById(id);
const fileInput = $("resumeFile");
let selectedFile = null;
let currentReport = null;

const roleSkills = {
"Python Developer":["python","sql","django","flask","oops","git","api","mysql","data structures","rest api"],
"Java Developer":["java","oops","spring boot","sql","mysql","jdbc","hibernate","git","data structures","rest api"],
"Web Developer":["html","css","javascript","bootstrap","react","php","mysql","responsive design","git","api"],
"Frontend Developer":["html","css","javascript","react","bootstrap","responsive design","typescript","git","api","figma"],
"Backend Developer":["python","java","sql","mysql","node.js","api","rest api","mongodb","git","authentication"],
"Full Stack Developer":["html","css","javascript","react","node.js","sql","mongodb","api","git","express"],
"Data Analyst":["python","sql","excel","power bi","tableau","pandas","numpy","data visualization","statistics","mysql"],
"Software Developer":["java","python","c++","sql","oops","data structures","algorithms","git","debugging","problem solving"],
"Machine Learning Engineer":["python","machine learning","deep learning","numpy","pandas","scikit-learn","tensorflow","sql","statistics","data visualization"],
"UI UX Designer":["figma","wireframing","prototyping","user research","ui design","ux design","adobe xd","html","css","design systems"]
};

function handleFile(file){
if(!file)return;
if(file.type!=="application/pdf"){
alert("Please upload a PDF file.");
fileInput.value="";
return;
}
if(file.size>5*1024*1024){
alert("Maximum file size is 5 MB.");
fileInput.value="";
return;
}
selectedFile=file;
$("fileInfo").textContent="✓ "+file.name+" selected successfully";
}

fileInput.addEventListener("change",()=>handleFile(fileInput.files[0]));

$("dropZone").addEventListener("dragover",e=>{
e.preventDefault();
$("dropZone").style.borderColor="#b69aff";
});

$("dropZone").addEventListener("dragleave",()=>{
$("dropZone").style.borderColor="";
});

$("dropZone").addEventListener("drop",e=>{
e.preventDefault();
const file=e.dataTransfer.files[0];
if(file){
const dt=new DataTransfer();
dt.items.add(file);
fileInput.files=dt.files;
handleFile(file);
}
});

async function extractPDF(file){
const buffer=await file.arrayBuffer();
const pdf=await pdfjsLib.getDocument({data:new Uint8Array(buffer)}).promise;
let text="";
for(let i=1;i<=pdf.numPages;i++){
const page=await pdf.getPage(i);
const content=await page.getTextContent();
text+=content.items.map(x=>x.str).join(" ")+" ";
}
return text.toLowerCase();
}

function hasSkill(text,skill){
const escaped=skill.replace(/[.*+?^${}()|[\]\\]/g,"\\$&");
return new RegExp("(^|[^a-z0-9+#.])"+escaped+"($|[^a-z0-9+#.])","i").test(text);
}

function qualityAnalysis(text){
const checks=[
["Email",/[\w.+-]+@[\w.-]+\.[a-z]{2,}/i],
["Phone",/(?:\+?\d[\d\s()-]{7,}\d)/],
["Education",/education|degree|bachelor|b\.tech|college|university/i],
["Experience",/experience|internship|work history/i],
["Projects",/projects|project|portfolio/i],
["Skills",/skills|technical skills|technologies/i],
["Summary",/summary|objective|profile/i],
["Achievements",/achievements|certifications|awards/i]
];
const found=checks.filter(x=>x[1].test(text)).map(x=>x[0]);
return {
score:Math.round(found.length/checks.length*100),
found,
missing:checks.filter(x=>!x[1].test(text)).map(x=>x[0])
};
}

$("analyzeBtn").addEventListener("click",async()=>{
const role=$("jobRole").value;
const jd=$("jobDescription").value.trim();

if(!selectedFile){alert("Please upload your resume.");return;}
if(!role){alert("Please select a job role.");return;}

$("analyzeBtn").disabled=true;
$("loading").classList.remove("hidden");
$("results").classList.add("hidden");

try{
const text=await extractPDF(selectedFile);
if(text.trim().length<30)throw new Error("No readable text found. Scanned PDFs need OCR.");

let required=roleSkills[role];

if(jd){
const jdSkills=required.filter(skill=>hasSkill(jd.toLowerCase(),skill));
if(jdSkills.length>0)required=[...new Set(jdSkills)];
}

const matched=required.filter(skill=>hasSkill(text,skill));
const missing=required.filter(skill=>!matched.includes(skill));
const match=Math.round(matched.length/required.length*100);
const quality=qualityAnalysis(text);

currentReport={
file:selectedFile.name,
role,match,quality:quality.score,
matched,missing,found:quality.found,
qualityMissing:quality.missing,
usedJD:!!jd
};

showResults(currentReport);

}catch(error){
alert("Analysis failed: "+error.message);
}finally{
$("loading").classList.add("hidden");
$("analyzeBtn").disabled=false;
}
});

function escapeHTML(str){
return String(str).replace(/[&<>"']/g,c=>({
"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
})[c]);
}

function showResults(r){
$("results").classList.remove("hidden");
$("roleName").textContent="Target Domain: "+r.role+(r.usedJD?" | Job description supplied":"");
$("matchScore").textContent=r.match+"%";
$("scoreCircle").style.background=`conic-gradient(#a78bfa ${r.match}%,#35415c ${r.match}%)`;
$("matchedCount").textContent=r.matched.length;
$("missingCount").textContent=r.missing.length;
$("atsScore").textContent=r.quality+"%";

let title="Keep Improving! 💡";
let message="Build your missing skills to improve job compatibility.";
if(r.match>=80){
title="Excellent Skill Match! ✨";
message="Your resume contains many skills required for this role.";
}else if(r.match>=60){
title="Good Potential! 🚀";
message="You have a good foundation. Improve the missing skills.";
}else if(r.match>=40){
title="Room to Grow! 💪";
message="Build your technical knowledge and practical experience.";
}

$("matchTitle").textContent=title;
$("matchMessage").textContent=message;

$("matchedSkills").innerHTML=r.matched.length?
r.matched.map(s=>`<span class="skill good">✓ ${escapeHTML(s)}</span>`).join(""):"<p>No matching skills detected.</p>";

$("missingSkills").innerHTML=r.missing.length?
r.missing.map(s=>`<span class="skill bad">+ ${escapeHTML(s)}</span>`).join(""):"<p>All checked skills detected!</p>";

const sections=["Email","Phone","Education","Experience","Projects","Skills","Summary","Achievements"];

$("qualityBreakdown").innerHTML=sections.map(s=>{
const found=r.found.includes(s);
return `<div class="quality-row">
<div class="quality-top"><span>${s}</span><strong>${found?"Found ✓":"Missing !"}</strong></div>
<div class="bar"><div class="fill" style="width:${found?100:0}%"></div></div>
</div>`;
}).join("");

let suggestions=[];
if(r.missing.length)suggestions.push("Consider learning these relevant skills: "+r.missing.join(", ")+".");
if(r.qualityMissing.length)suggestions.push("Improve your resume by adding: "+r.qualityMissing.join(", ")+".");
suggestions.push("Highlight your relevant skills and practical projects in your resume.");
suggestions.push("Use clear project descriptions that explain your contribution and technologies used.");

$("suggestions").innerHTML=suggestions.map(s=>`<div class="suggestion">✦ ${escapeHTML(s)}</div>`).join("");

$("results").scrollIntoView({behavior:"smooth"});
}

$("downloadBtn").addEventListener("click",()=>{
if(!currentReport)return;
const r=currentReport;
const content=`RESUMIND AI - RESUME ANALYSIS REPORT

Resume: ${r.file}
Target Role: ${r.role}

JOB MATCH: ${r.match}%
RESUME QUALITY: ${r.quality}%

MATCHED SKILLS:
${r.matched.join(", ")||"None"}

MISSING SKILLS:
${r.missing.join(", ")||"None"}

RESUME SECTIONS FOUND:
${r.found.join(", ")}

SECTIONS TO IMPROVE:
${r.qualityMissing.join(", ")}

Method: Rule-based keyword matching.
${r.usedJD?"Custom job description supplied.":"Standard job role profile used."}

Note: This is an estimate, not a hiring decision.`;

const blob=new Blob([content],{type:"text/plain;charset=utf-8"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;
a.download="Resumind_AI_Report.txt";
a.click();
URL.revokeObjectURL(url);
});

$("resetBtn").addEventListener("click",()=>{
selectedFile=null;
currentReport=null;
fileInput.value="";
$("fileInfo").textContent="";
$("jobRole").value="";
$("jobDescription").value="";
$("results").classList.add("hidden");
document.querySelector(".panel").scrollIntoView({behavior:"smooth"});
});
</script>

</body>
</html>
