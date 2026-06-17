# Project-Amaze

```javascript
const express = require("express");
const axios = require("axios");

const app = express();
app.use(express.json());

const VERIFY_TOKEN = process.env.VERIFY_TOKEN;
const ACCESS_TOKEN = process.env.ACCESS_TOKEN;
const PHONE_NUMBER_ID = process.env.PHONE_NUMBER_ID;

// Webhook verification
app.get("/webhook", (req, res) => {
  const mode = req.query["hub.mode"];
  const token = req.query["hub.verify_token"];
  const challenge = req.query["hub.challenge"];

  if (mode === "subscribe" && token === VERIFY_TOKEN) {
    return res.status(200).send(challenge);
  }

  res.sendStatus(403);
});

// Incoming messages
app.post("/webhook", async (req, res) => {
  try {
    const entry = req.body.entry?.[0];
    const change = entry?.changes?.[0];
    const message = change?.value?.messages?.[0];

    if (!message || message.type !== "text") {
      return res.sendStatus(200);
    }

    const from = message.from;
    const text = message.text.body.trim().toLowerCase();

    let reply = null;

    switch (text) {
      case "/help":
        reply =
`Available commands:
/help - Show commands
/ping - Check bot status
/time - Current server time
/about - About this bot`;
        break;

      case "/ping":
        reply = "Pong! 🏓";
        break;

      case "/time":
        reply = `Server time: ${new Date().toLocaleString()}`;
        break;

      case "/about":
        reply = "WhatsApp Bot powered by Meta Cloud API and Node.js";
        break;

      default:
        if (text.startsWith("/echo ")) {
          reply = text.replace("/echo ", "");
        }
    }

    if (reply) {
      await axios.post(
        `https://graph.facebook.com/v23.0/${PHONE_NUMBER_ID}/messages`,
        {
          messaging_product: "whatsapp",
          to: from,
          text: { body: reply }
        },
        {
          headers: {
            Authorization: `Bearer ${ACCESS_TOKEN}`,
            "Content-Type": "application/json"
          }
        }
      );
    }

    res.sendStatus(200);
  } catch (error) {
    console.error(error.response?.data || error.message);
    res.sendStatus(500);
  }
});

app.listen(3000, () => {
  console.log("Bot running on port 3000");
});
```

Install dependencies:

```bash
npm install express axios
```

Set environment variables:

```bash
VERIFY_TOKEN=your_verify_token
ACCESS_TOKEN=your_meta_access_token
PHONE_NUMBER_ID=your_phone_number
