
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI Text Summarizer</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background: linear-gradient(135deg, #10172a, #48318a);
    min-height: 100vh;
    padding: 35px 15px;
}

.container {
    max-width: 900px;
    margin: auto;
    background: white;
    padding: 35px;
    border-radius: 20px;
    box-shadow: 0 10px 35px #0005;
}

h1 {
    text-align: center;
    color: #4338ca;
    margin-bottom: 10px;
    font-size: 35px;
}

.subtitle {
    text-align: center;
    color: #64748b;
    margin-bottom: 30px;
}

h3 {
    margin: 20px 0 12px;
    color: #312e81;
}

textarea {
    width: 100%;
    height: 180px;
    padding: 15px;
    border: 2px solid #cbd5e1;
    border-radius: 12px;
    font-size: 16px;
    resize: vertical;
}

textarea:focus {
    outline: none;
    border-color: #6366f1;
}

button {
    padding: 13px 20px;
    margin: 15px 8px 0 0;
    border: none;
    border-radius: 9px;
    background: #4f46e5;
    color: white;
    font-size: 15px;
    cursor: pointer;
}

button:hover {
    opacity: 0.85;
}

.clear {
    background: #dc2626;
}

.copy {
    background: #059669;
}

.download {
    background: #0f766e;
}

.output {
    background: #eef2ff;
    border-left: 5px solid #6366f1;
    padding: 20px;
    border-radius: 10px;
    min-height: 100px;
    line-height: 1.7;
    white-space: pre-wrap;
    overflow-wrap: anywhere;
}

.count {
    color: #64748b;
    margin-top: 10px;
}

.status {
    margin-top: 15px;
    color: #059669;
}

.footer {
    text-align: center;
    margin-top: 30px;
    color: #64748b;
}

@media(max-width: 600px) {
    .container {
        padding: 20px;
    }

    h1 {
        font-size: 26px;
    }
}
</style>
</head>

<body>

<div class="container">

<h1>🤖 AI TEXT SUMMARIZER</h1>

<p class="subtitle">
Transform Long Text Into Short And Meaningful Summaries
</p>

<h3>📝 Enter Your Text</h3>

<textarea id="inputText"
placeholder="Enter your long text here..."></textarea>

<p class="count" id="inputCount">Words: 0</p>

<button onclick="summarizeText()">✨ Generate Summary</button>
<button class="clear" onclick="clearText()">Clear</button>

<h3>📄 Generated Summary</h3>

<div class="output" id="outputText">
Your summary will appear here...
</div>

<p class="count" id="outputCount">Summary Words: 0</p>

<button class="copy" onclick="copySummary()">📋 Copy Summary</button>
<button class="download" onclick="downloadSummary()">⬇ Download</button>

<p class="status" id="status"></p>

<div class="footer">
AI Text Summarizer | HTML | CSS | JavaScript
</div>

</div>

<script>

const input = document.getElementById("inputText");
const output = document.getElementById("outputText");

function wordCount(text) {
    return text.trim() ? text.trim().split(/\s+/).length : 0;
}

input.addEventListener("input", function() {
    document.getElementById("inputCount").innerText =
        "Words: " + wordCount(input.value);
});

function summarizeText() {

    const text = input.value.trim();

    if (!text) {
        alert("Please enter some text!");
        return;
    }

    // Simple extractive summary (not an AI model)
    const sentences = text.match(/[^.!?]+[.!?]+|[^.!?]+$/g) || [text];

    const count = Math.max(1, Math.ceil(sentences.length / 3));

    const summary = sentences.slice(0, count).join(" ").trim();

    output.innerText = summary;

    document.getElementById("outputCount").innerText =
        "Summary Words: " + wordCount(summary);

    document.getElementById("status").innerText =
        "Summary generated successfully!";
}

function clearText() {
    input.value = "";
    output.innerText = "Your summary will appear here...";
    document.getElementById("inputCount").innerText = "Words: 0";
    document.getElementById("outputCount").innerText = "Summary Words: 0";
    document.getElementById("status").innerText = "";
}

function copySummary() {
    const text = output.innerText;

    if (!text || text === "Your summary will appear here...") {
        alert("Generate a summary first!");
        return;
    }

    navigator.clipboard.writeText(text).then(() => {
        document.getElementById("status").innerText =
            "Summary copied successfully!";
    }).catch(() => {
        document.getElementById("status").innerText =
            "Copy failed. Please select and copy manually.";
    });
}

function downloadSummary() {
    const text = output.innerText;

    if (!text || text === "Your summary will appear here...") {
        alert("Generate a summary first!");
        return;
    }

    const blob = new Blob([text], {type: "text/plain"});
    const url = URL.createObjectURL(blob);

    const link = document.createElement("a");
    link.href = url;
    link.download = "AI_Summary.txt";
    link.click();

    URL.revokeObjectURL(url);
}

</script>

</body>
</html>

