# CodeAlpha_Random-Quote-Generator
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Random Quote Generator</title>

<style>
    body {
        font-family: Arial, sans-serif;
        background: #f4f6f8;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        margin: 0;
    }

    .quote-box {
        background: #ffffff;
        width: 350px;
        padding: 25px;
        border-radius: 10px;
        box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        text-align: center;
    }

    .quote {
        font-size: 18px;
        margin-bottom: 15px;
    }

    .author {
        font-size: 14px;
        color: #555;
        margin-bottom: 20px;
    }

    button {
        padding: 8px 14px;
        border: none;
        border-radius: 5px;
        cursor: pointer;
        background: #007bff;
        color: white;
        font-size: 14px;
    }
</style>
</head>

<body>

<div class="quote-box">
    <div class="quote" id="quoteText">Loading...</div>
    <div class="author" id="authorText"></div>
    <button onclick="newQuote()">New Quote</button>
</div>

<script>
const quotes = [
    { text: "Believe you can and you're halfway there.", author: "Theodore Roosevelt" },
    { text: "Success is not final, failure is not fatal.", author: "Winston Churchill" },
    { text: "Dream big and dare to fail.", author: "Norman Vaughan" },
    { text: "Do what you can, with what you have, where you are.", author: "Theodore Roosevelt" },
    { text: "The future depends on what you do today.", author: "Mahatma Gandhi" }
];

function newQuote() {
    const random = Math.floor(Math.random() * quotes.length);
    document.getElementById("quoteText").innerText = `"${quotes[random].text}"`;
    document.getElementById("authorText").innerText = `— ${quotes[random].author}`;
}

// Load random quote on app open
newQuote();
</script>

</body>
</html>
