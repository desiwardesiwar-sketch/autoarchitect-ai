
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
</html>
