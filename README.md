
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AutoArchitect AI 2.0</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#08111f;color:#edf3ff;font-family:Arial,sans-serif}
header{padding:22px 6%;border-bottom:1px solid #263751;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:10px}
.logo{font-size:24px;color:#66b4ff;font-weight:bold}
.version{color:#9eb4d0;font-size:12px}
main{max-width:1100px;margin:45px auto;padding:20px}
.hero{text-align:center;margin-bottom:30px}
h1{font-size:38px;margin-bottom:10px}
p{color:#a8b8d0;line-height:1.6}
.panel{background:#111e31;border:1px solid #293e5c;border-radius:14px;padding:24px;margin-bottom:20px}
label{display:block;font-weight:bold;margin:16px 0 9px}
textarea,select{width:100%;padding:14px;background:#091526;color:white;border:1px solid #344a69;border-radius:8px;font-size:15px}
textarea{min-height:130px}
button{background:#2388ed;color:white;border:0;padding:13px 20px;border-radius:8px;font-weight:bold;cursor:pointer;margin-top:18px}
button:hover{background:#126bc5}
.secondary{background:#263b58}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:13px}
.metric{background:#0b192b;border:1px solid #304562;padding:18px;border-radius:10px}
.metric strong{display:block;font-size:25px;color:#69b7ff;margin-top:8px}
.result-section{background:#0b192b;border:1px solid #2c4565;padding:18px;border-radius:10px;margin:13px 0}
.result-section h3{color:#72baff;margin-top:0}
.item{padding:10px;margin:8px 0;background:#172941;border-radius:6px;border-left:3px solid #398ee8}
#output{display:none}
footer{text-align:center;color:#8294ae;padding:30px;font-size:13px}
</style>
</head>
<body>
<header>
<div class="logo">AutoArchitect AI</div>
<div class="version">VERSION 2.0 | ARCHITECTURE INTELLIGENCE</div>
</header>

<main>
<section class="hero">
<h1>Design smarter software.</h1>
<p>Transform an idea into a structured software architecture with intelligent project analysis.</p>
</section>

<section class="panel">
<h2>Project Intelligence Engine</h2>
<p>Describe your software product to generate its initial technical blueprint.</p>

<label for="idea">Software project description</label>
<textarea id="idea" placeholder="Describe your software idea, its users, features and purpose..."></textarea>

<label for="type">Application type</label>
<select id="type">
<option>Web Application</option>
<option>SaaS Platform</option>
<option>Mobile Application</option>
<option>AI Application</option>
<option>Marketplace</option>
<option>Enterprise Software</option>
</select>

<button onclick="analyze()">Analyze & Generate Architecture</button>
<p id="status"></p>
</section>

<section id="output" class="panel">
<h2>Architecture Intelligence Report</h2>
<div class="grid">
<div class="metric">Complexity score<strong id="score">0/100</strong></div>
<div class="metric">Detected components<strong id="count">0</strong></div>
<div class="metric">Project level<strong id="level">-</strong></div>
</div>

<div class="result-section">
<h3>1. Project Overview</h3>
<div id="overview"></div>
</div>

<div class="result-section">
<h3>2. Proposed Architecture</h3>
<div id="architecture"></div>
</div>

<div class="result-section">
<h3>3. Database Design Suggestions</h3>
<div id="database"></div>
</div>

<div class="result-section">
<h3>4. Missing Feature Detection</h3>
<div id="missing"></div>
</div>

<div class="result-section">
<h3>5. Development Priorities</h3>
<div id="priorities"></div>
</div>

<div class="result-section">
<h3>6. Technical Recommendations</h3>
<div id="recommendations"></div>
</div>

<button onclick="download()">Download Architecture Blueprint</button>
<button class="secondary" onclick="window.print()">Print Blueprint</button>
</section>
</main>

<footer>AutoArchitect AI © 2026 | Architecture Intelligence Prototype</footer>

<script>
let lastReport="";

function addItems(id,items){
document.getElementById(id).innerHTML=items.map(x=>'<div class="item">'+x+'</div>').join("");
}

function analyze(){
const idea=document.getElementById("idea").value.trim();
const type=document.getElementById("type").value;
const status=document.getElementById("status");

if(idea.length<15){
status.textContent="Please enter at least 15 characters describing your project.";
return;
}

const t=idea.toLowerCase();

const features=[
{key:["login","register","account","user","student","customer"],name:"User authentication and account management",table:"Users"},
{key:["payment","purchase","subscription","buy","sell","checkout"],name:"Payment and transaction management",table:"Transactions"},
{key:["course","lesson","education","learning","quiz"],name:"Learning and course management",table:"Courses"},
{key:["chat","message","communication"],name:"Messaging and communication",table:"Messages"},
{key:["booking","appointment","reservation"],name:"Booking and scheduling",table:"Bookings"},
{key:["product","inventory","stock","marketplace"],name:"Product and inventory management",table:"Products"},
{key:["ai","artificial intelligence","recommendation"],name:"AI integration and recommendation layer",table:"AI_Requests"},
{key:["progress","tracking","analytics","report"],name:"Analytics and progress tracking",table:"Analytics"},
{key:["notification","alert","email"],name:"Notification system",table:"Notifications"},
{key:["admin","manage","dashboard"],name:"Administration and dashboard",table:"Admin_Settings"}
];

const detected=features.filter(f=>f.key.some(k=>t.includes(k)));
const base=[
"Frontend user interface",
"Backend application logic",
"Database and data management",
"Input validation and error handling",
"Security and access controls",
"Automated testing"
];

const architecture=[...base,...detected.map(f=>f.name)];
const database=["Users","Projects","System_Logs",...detected.map(f=>f.table)];
const uniqueDatabase=[...new Set(database)];

const missing=[];
if(!t.includes("security"))missing.push("Explicit security and access-control requirements");
if(!t.includes("backup"))missing.push("Data backup and recovery strategy");
if(!t.includes("test"))missing.push("Testing and quality assurance requirements");
if(!t.includes("admin"))missing.push("Administrator management interface");
if(!t.includes("privacy"))missing.push("Data privacy and retention policy");
if(!t.includes("error"))missing.push("Error handling and recovery requirements");

const complexity=Math.min(95,20+detected.length*8+
(idea.length>250?15:idea.length>100?8:0)+
(type==="Enterprise Software"?15:0)+
(type==="AI Application"?12:0));

const level=complexity<40?"Basic":complexity<70?"Intermediate":"Advanced";

const priorities=[
"1. Define and validate project requirements.",
"2. Design the frontend screens and user journeys.",
"3. Create the database structure.",
"4. Develop backend APIs and core logic.",
"5. Connect frontend and backend components.",
"6. Add authentication, security and validation.",
"7. Test functionality and fix defects.",
"8. Prepare deployment and monitoring."
];

const recommendations=[
"Begin with a small Minimum Viable Product (MVP).",
"Use a modular architecture so components can evolve independently.",
"Validate database relationships before development.",
"Protect sensitive data and restrict access by role.",
"Test each component before integrating the full system.",
"Validate all technical choices against actual project requirements."
];

document.getElementById("score").textContent=complexity+"/100";
document.getElementById("count").textContent=architecture.length;
document.getElementById("level").textContent=level;

document.getElementById("overview").textContent=
"Project: "+type+"\nDescription: "+idea+
"\nComplexity: "+level+
"\nThis is an initial automated assessment, not a verified engineering estimate.";

addItems("architecture",architecture);
addItems("database",uniqueDatabase);
addItems("missing",missing);
addItems("priorities",priorities);
addItems("recommendations",recommendations);

lastReport=
"AUTOARCHITECT AI 2.0 — ARCHITECTURE BLUEPRINT\n\n"+
"PROJECT TYPE: "+type+"\n"+
"PROJECT IDEA: "+idea+"\n"+
"COMPLEXITY SCORE: "+complexity+"/100 ("+level+")\n\n"+
"ARCHITECTURE:\n"+architecture.join("\n")+
"\n\nDATABASE SUGGESTIONS:\n"+uniqueDatabase.join("\n")+
"\n\nMISSING FEATURES TO CONSIDER:\n"+missing.join("\n")+
"\n\nDEVELOPMENT PRIORITIES:\n"+priorities.join("\n")+
"\n\nRECOMMENDATIONS:\n"+recommendations.join("\n")+
"\n\nLIMITATION: This is a rule-based prototype. It does not yet use an AI model, inspect real code, generate executable software or validate an actual database schema.";

document.getElementById("output").style.display="block";
status.textContent="Architecture analysis completed.";
document.getElementById("output").scrollIntoView({behavior:"smooth"});
}

function download(){
if(!lastReport)return;
const blob=new Blob([lastReport],{type:"text/plain"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;
a.download="AutoArchitect-AI-Blueprint.txt";
a.click();
URL.revokeObjectURL(url);
}
</script>
</body>
</html>
