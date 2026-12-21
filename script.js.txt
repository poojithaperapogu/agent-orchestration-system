
const API_URL = "http://127.0.0.1:8000/execute";

// Agent configuration
const agents = [
    {
        id: "orchestrator",
        name: "Orchestrator Agent",
        key: "execution_plan"
    },
    {
        id: "research",
        name: "Research Agent",
        key: "research"
    },
    {
        id: "analysis",
        name: "Analysis Agent",
        key: "analysis"
    },
    {
        id: "writer",
        name: "Writer Agent",
        key: "final_answer"
    }
];

// DOM Elements
const taskInput = document.getElementById("taskInput");
const runButton = document.getElementById("runButton");
const progressBar = document.getElementById("progress");
const progressText = document.getElementById("progressText");
const results = document.getElementById("results");


// ==============================
// UPDATE AGENT STATUS
// ==============================

function updateAgent(id, status) {

    const card = document.getElementById(id);

    if (!card) return;

    card.classList.remove("active", "done");

    const statusElement =
        card.querySelector(".agent-status");

    if (statusElement) {
        statusElement.textContent = status;
    }

    if (status === "Running...") {
        card.classList.add("active");
    }

    if (status === "Completed") {
        card.classList.add("done");
    }
}


// ==============================
// RESET AGENTS
// ==============================

function resetAgents() {

    agents.forEach(agent => {
        updateAgent(agent.id, "Waiting...");
    });

    updateProgress(0, "Initializing workflow...");
}


// ==============================
// UPDATE PROGRESS
// ==============================

function updateProgress(value, message) {

    progressBar.style.width = value + "%";

    progressText.textContent = message;
}


// ==============================
// DISPLAY RESULTS
// ==============================

function displayResult(title, content) {

    const section = document.createElement("div");

    section.style.marginTop = "22px";

    const heading = document.createElement("h3");

    heading.textContent = title;

    heading.style.color = "#60a5fa";

    const paragraph = document.createElement("p");

    paragraph.className = "result-content";

    paragraph.textContent =
        content || "No output received.";

    section.appendChild(heading);

    section.appendChild(paragraph);

    results.appendChild(section);
}


// ==============================
// EXECUTE AGENT WORKFLOW
// ==============================

async function runTask() {

    const task = taskInput.value.trim();

    // Validate task
    if (!task) {

        alert("Please enter your task!");

        taskInput.focus();

        return;
    }

    // Prevent duplicate requests
    runButton.disabled = true;

    runButton.textContent = "Executing Workflow...";

    results.innerHTML = "";

    resetAgents();

    try {

        // Call FastAPI backend
        const response = await fetch(API_URL, {

            method: "POST",

            headers: {
                "Content-Type": "application/json"
            },

            body: JSON.stringify({
                task: task
            })

        });

        // Check API response
        if (!response.ok) {

            throw new Error(
                "Server error: HTTP " + response.status
            );

        }

        const data = await response.json();

        // Process each agent result
        agents.forEach((agent, index) => {

            // Mark agent as running
            updateAgent(agent.id, "Running...");

            updateProgress(
                index * 25,
                agent.name + " processing..."
            );

            // Display agent output
            displayResult(
                agent.name,
                data[agent.key]
            );

            // Mark agent completed
            updateAgent(agent.id, "Completed");

            updateProgress(
                (index + 1) * 25,
                agent.name + " completed"
            );

        });

        // Final status
        updateProgress(
            100,
            "All agents completed successfully!"
        );

    } catch (error) {

        console.error("Workflow Error:", error);

        updateProgress(
            0,
            "Workflow execution failed."
        );

        const errorMessage = document.createElement("p");

        errorMessage.className = "error";

        errorMessage.textContent =
            "Error: " + error.message;

        results.appendChild(errorMessage);

    } finally {

        runButton.disabled = false;

        runButton.textContent = "▶ Execute Workflow";

    }

}


// ==============================
// ENTER KEY SUPPORT
// ==============================

taskInput.addEventListener("keydown", function(event) {

    if (event.key === "Enter" && event.ctrlKey) {

        runTask();

    }

});


// ==============================
// INITIALIZE DASHBOARD
// ==============================

resetAgents();

console.log(
    "Agent Orchestration Dashboard Initialized!"
);
