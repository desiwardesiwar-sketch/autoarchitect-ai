
<script>
(function(){
const section=document.createElement("section");
section.className="panel";
section.style.maxWidth="1050px";
section.style.margin="25px auto";
section.style.padding="24px";
section.innerHTML=`
<h2>Requirements Intelligence Generator</h2>
<p>Transform your software idea into structured engineering requirements.</p>
<button id="reqGenerate">Generate Requirements</button>
<div id="reqOutput" style="display:none;margin-top:20px"></div>
`;
document.querySelector("main").appendChild(section);

document.getElementById("reqGenerate").addEventListener("click",function(){
const idea=document.getElementById("idea").value.trim();
const output=document.getElementById("reqOutput");

if(idea.length<15){
output.style.display="block";
output.textContent="Please enter your software idea in the Project Intelligence Engine first.";
return;
}

const t=idea.toLowerCase();

const requirements=[
"REQ-01: The system shall provide an accessible user interface.",
"REQ-02: The system shall validate user inputs.",
"REQ-03: The system shall provide the core functionality described in the project idea.",
"REQ-04: The system shall handle errors without losing user data.",
"REQ-05: The system shall protect stored information."
];

const roles=["End User","System Administrator"];

const stories=[
"As a user, I want to access the application so I can use its features.",
"As an administrator, I want to manage the application so I can maintain it."
];

const acceptance=[
"The application loads successfully.",
"Required inputs are validated.",
"Invalid inputs produce understandable error messages.",
"Core functions produce the expected results."
];

if(t.includes("payment")||t.includes("purchase")){
requirements.push("REQ-06: The system shall record and track transactions.");
stories.push("As a customer, I want to complete a purchase so I can access a product or service.");
acceptance.push("Transactions must be verified before being marked successful.");
}

if(t.includes("student")||t.includes("course")||t.includes("learning")){
requirements.push("REQ-07: The system shall manage courses and learning progress.");
roles.push("Instructor");
stories.push("As a student, I want to track my learning progress so I can understand my development.");
acceptance.push("Student progress must be saved and displayed correctly.");
}

if(t.includes("notification")||t.includes("alert")){
requirements.push("REQ-08: The system shall provide relevant notifications.");
acceptance.push("Notifications must display the correct event information.");
}

if(t.includes("ai")||t.includes("artificial intelligence")){
requirements.push("REQ-09: The system shall provide an AI integration layer.");
stories.push("As a user, I want intelligent assistance so I can complete tasks more efficiently.");
}

const nonFunctional=[
"Performance: Define acceptable response times.",
"Security: Protect sensitive information and restrict access.",
"Reliability: Handle failures safely.",
"Usability: Provide clear navigation and understandable messages.",
"Scalability: Design components for future growth.",
"Accessibility: Support keyboard navigation and readable interfaces."
];

const tasks=[
"Define detailed project requirements.",
"Design user journeys and interface screens.",
"Define database entities and relationships.",
"Build the core application functionality.",
"Implement authentication and permissions.",
"Connect application components.",
"Run functional and security tests.",
"Prepare deployment and monitoring."
];

const escapeHTML=s=>s.replace(/[&<>"']/g,c=>({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"}[c]));

const block=(title,items)=>`
<div style="background:#0b192b;border:1px solid #304562;border-radius:10px;padding:16px;margin:13px 0">
<h3 style="color:#72baff">${title}</h3>
${items.map(x=>`<p style="padding:9px;background:#172941;border-radius:5px;color:#eaf0ff">${escapeHTML(x)}</p>`).join("")}
</div>`;

const report=[
"PROJECT IDEA\n"+idea,
"FUNCTIONAL REQUIREMENTS\n"+requirements.join("\n"),
"NON-FUNCTIONAL REQUIREMENTS\n"+nonFunctional.join("\n"),
"USER ROLES\n"+roles.join("\n"),
"USER STORIES\n"+stories.join("\n"),
"ACCEPTANCE CRITERIA\n"+acceptance.join("\n"),
"DEVELOPMENT TASKS\n"+tasks.join("\n")
].join("\n\n");

output.innerHTML=
block("1. Functional Requirements",requirements)+
block("2. Non-Functional Requirements",nonFunctional)+
block("3. User Roles",roles)+
block("4. User Stories",stories)+
block("5. Acceptance Criteria",acceptance)+
block("6. Development Tasks",tasks)+
'<button id="reqDownload">Download Requirements</button>'+
'<p style="color:#9eb4d0">Generated using initial rule-based logic. Review and validate requirements before development.</p>';

output.style.display="block";

document.getElementById("reqDownload").onclick=function(){
const blob=new Blob([report],{type:"text/plain"});
const url=URL.createObjectURL(blob);
const a=document.createElement("a");
a.href=url;
a.download="AutoArchitect-Requirements.txt";
a.click();
URL.revokeObjectURL(url);
};
});
})();
</script>
</body>
<section class="panel" id="code-engine" style="max-width:900px;margin:35px auto">
  <h2>AutoArchitect AI — Code Generation Engine</h2>
  <p>Generate a starter web application from your project description.</p>

  <label for="codeIdea">Describe the application</label>
  <textarea id="codeIdea" placeholder="Example: A student task manager with task creation and completion tracking."></textarea>

  <label for="codeType">Choose starter application</label>
  <select id="codeType">
    <option value="dashboard">Business dashboard</option>
    <option value="tasks">Task manager</option>
    <option value="landing">Landing page</option>
  </select>

  <button onclick="generateStarterCode()">Generate starter code</button>

  <div id="codeStatus" role="status"></div>
  <div class="tabs" style="margin-top:18px">
    <button class="tab active" onclick="showCode('html')">HTML</button>
    <button class="tab" onclick="showCode('css')">CSS</button>
    <button class="tab" onclick="showCode('js')">JavaScript</button>
  </div>
  <textarea id="generatedCode" rows="14" readonly placeholder="Your generated code will appear here."></textarea>
  <div class="actions">
    <button onclick="downloadSource()">Download source file</button>
    <button class="secondary" onclick="previewStarter()">Live preview</button>
  </div>
  <iframe id="starterPreview" title="Generated application preview"
    sandbox="allow-scripts"
    style="width:100%;height:350px;background:white;border:1px solid #293650;border-radius:10px;margin-top:18px"></iframe>
</section>

<script>
let starterFiles = {html:"",css:"",js:""};
let selectedCode = "html";

function generateStarterCode(){
  const idea = document.getElementById("codeIdea").value.trim();
  const type = document.getElementById("codeType").value;

  if(idea.length < 5){
    document.getElementById("codeStatus").textContent =
      "Please describe your application first.";
    return;
  }

  let title = type === "tasks" ? "Task Manager" :
              type === "landing" ? "Welcome to Our Platform" :
              "Business Dashboard";

  let content = type === "tasks"
    ? `<main><h1>${title}</h1><p>${escapeHTML(idea)}</p>
       <input id="taskInput" placeholder="Enter a task">
       <button onclick="addTask()">Add task</button>
       <ul id="taskList"></ul></main>`
    : type === "landing"
    ? `<main><h1>${title}</h1><p>${escapeHTML(idea)}</p>
       <button onclick="alert('Welcome!')">Get started</button></main>`
    : `<main><h1>${title}</h1><p>${escapeHTML(idea)}</p>
       <div class="cards"><article><h2>Projects</h2><strong>12</strong></article>
       <article><h2>Users</h2><strong>128</strong></article>
       <article><h2>Progress</h2><strong>76%</strong></article></div></main>`;

  starterFiles.html = `<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>${title}</title>
<link rel="stylesheet" href="style.css"></head>
<body>${content}
<script src="script.js"><\/script>
</body></html>`;

  starterFiles.css = `body{font-family:Arial,sans-serif;background:#f2f5fb;color:#17223b;margin:0;padding:35px}
main{max-width:850px;margin:auto;background:white;padding:30px;border-radius:15px}
h1{color:#3456a0}
button{background:#3456a0;color:white;border:0;padding:12px 18px;border-radius:7px;cursor:pointer}
input{padding:12px;border:1px solid #ccc;border-radius:7px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:15px}
article{background:#eef2ff;padding:20px;border-radius:10px}
article strong{font-size:28px}`;

  starterFiles.js = `function addTask(){
 const input=document.getElementById("taskInput");
 if(!input || !input.value.trim()) return;
 const item=document.createElement("li");
 item.textContent=input.value.trim();
 document.getElementById("taskList").appendChild(item);
 input.value="";
}`;

  document.getElementById("codeStatus").textContent =
    "Starter application generated. Review each code section.";
  showCode("html");
}

function showCode(file){
  selectedCode=file;
  document.getElementById("generatedCode").value =
    starterFiles[file] || "Generate your application first.";
}

function downloadSource(){
  if(!starterFiles[selectedCode]){
    document.getElementById("codeStatus").textContent =
      "Generate starter code first.";
    return;
  }
  const names={html:"index.html",css:"style.css",js:"script.js"};
  const blob=new Blob([starterFiles[selectedCode]],{type:"text/plain"});
  const url=URL.createObjectURL(blob);
  const link=document.createElement("a");
  link.href=url;
  link.download=names[selectedCode];
  link.click();
  URL.revokeObjectURL(url);
}

function previewStarter(){
  if(!starterFiles.html){
    document.getElementById("codeStatus").textContent =
      "Generate starter code first.";
    return;
  }
  const html=starterFiles.html.replace(
    '<link rel="stylesheet" href="style.css">',
    '<style>'+starterFiles.css+'</style>'
  ).replace(
    '<script src="script.js"><\/script>',
    '<script>'+starterFiles.js+'<\/script>'
  );
  document.getElementById("starterPreview").srcdoc=html;
}
</script>
</body>
</html>

</html>
