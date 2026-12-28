# Nova.ai.comimport os
import json
import random
from datetime import datetime
from flask import Flask, request, jsonify, render_template_string
from openai import OpenAI

app = Flask(__nova.ai__)

client = OpenAI(
    api_key=os.environ.get("OPENAI_API_KEY")
)

AI_NAME = "NOVA AI"

HTML = """
<!DOCTYPE html>
<html>
<head>
<title>NOVA AI</title>
<meta name="viewport" content="width=device-width, initial-scale=1">
<style>
* { box-sizing: border-box; }
body {
    margin: 0;
    background: #080d19;
    color: white;
    font-family: Arial, sans-serif;
}
header {
    padding: 20px;
    background: #111a2e;
    text-align: center;
    font-size: 25px;
    font-weight: bold;
    color: #65a9ff;
}
#chat {
    height: 75vh;
    overflow-y: auto;
    padding: 20px;
}
.message {
    padding: 13px;
    margin: 12px 0;
    border-radius: 12px;
    max-width: 85%;
    white-space: pre-wrap;
    line-height: 1.5;
}
.user {
    background: #2459a5;
    margin-left: auto;
}
.ai {
    background: #18243b;
    margin-right: auto;
}
#controls {
    display: flex;
    gap: 8px;
    padding: 15px;
    background: #111a2e;
}
input {
    flex: 1;
    padding: 14px;
    border: none;
    border-radius: 9px;
    background: #25334b;
    color: white;
    outline: none;
}
button {
    padding: 13px 18px;
    border: none;
    border-radius: 9px;
    background: #3985ff;
    color: white;
    font-weight: bold;
    cursor: pointer;
}
button:disabled { opacity: .5; }
</style>
</head>
<body>

<header>⚡ NOVA AI</header>

<div id="chat">
<div class="message ai">
Hello! I'm NOVA AI. What can I help you with?
</div>
</div>

<div id="controls">
<input id="prompt" placeholder="Ask NOVA AI anything..."
onkeydown="if(event.key==='Enter') sendMessage()">
<button id="send" onclick="sendMessage()">Send</button>
</div>

<script>
const chat = document.getElementById("chat");
const input = document.getElementById("prompt");
const sendButton = document.getElementById("send");

function addMessage(text, type) {
    const div = document.createElement("div");
    div.className = "message " + type;
    div.textContent = text;
    chat.appendChild(div);
    chat.scrollTop = chat.scrollHeight;
    return div;
}

async function sendMessage() {
    const message = input.value.trim();
    if (!message) return;

    addMessage(message, "user");
    input.value = "";
    sendButton.disabled = true;

    const loading = addMessage("NOVA AI is thinking...", "ai");

    try {
        const response = await fetch("/chat", {
            method: "POST",
            headers: {"Content-Type": "application/json"},
            body: JSON.stringify({message})
        });

        const data = await response.json();

        if (!response.ok) {
            throw new Error(data.error || "Something went wrong.");
        }

        loading.textContent = data.reply;

    } catch (error) {
        loading.textContent = "Error: " + error.message;
    }

    sendButton.disabled = false;
    input.focus();
}

</script>
</body>
</html>
"""

@app.route("/")
def home():
    return render_template_string(HTML)

@app.route("/chat", methods=["POST"])
def chat():
    message = request.json.get("message", "").strip()

    if not message:
        return jsonify({"error": "Please enter a message."}), 400

    try:
        response = client.responses.create(
            model="gpt-4.1-mini",
            instructions=(
                "You are NOVA AI, a helpful, friendly and intelligent "
                "AI assistant. Answer clearly and accurately."
            ),
            input=message
        )

        return jsonify({
            "reply": response.output_text
        })

    except Exception:
        return jsonify({
            "error": "AI connection failed. Check your API key."
        }), 500

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000, debug=False)
