# BitcoinTracker
A lightweight (~50 lines) Python app that monitors Bitcoin prices via the CoinMarketCap API and sends real-time alerts through IFTTT webhooks. Get emergency drop notifications or regular updates via Telegram, phone, or email. Easily extendable to other cryptocurrencies and services.

📌 Features
📉 Emergency alerts when Bitcoin price drops below a set threshold

📢 Regular updates delivered to Telegram, phone notifications, or email

🌐 Works with any cryptocurrency supported by CoinMarketCap

⚡ Minimal dependencies, quick to set up

🔌 Easily integrates with other IFTTT-supported services

🛠 Tech Stack
Python 3.x

Requests (HTTP requests library)

CoinMarketCap API (for live price data)

IFTTT Webhooks (for triggering notifications)

📦 Installation
Clone the repository

bash
Copy
Edit
git clone https://github.com/yourusername/bitcoin-price-notifications.git
cd bitcoin-price-notifications
Install dependencies

bash
Copy
Edit
pip install requests
Set up a CoinMarketCap API key

Sign up at CoinMarketCap Developer Portal

Generate an API key and store it in your script as API_KEY

Create IFTTT Webhooks

Go to IFTTT and enable the Webhooks service

Create two applets:

Price drop alert (Trigger → Webhook, Action → Notification/Telegram)

Regular price update (Trigger → Webhook, Action → Notification/Telegram)

Get your Webhook URL from the Webhooks service settings

⚙️ Configuration
Update config.py or variables in your script:

python
Copy
Edit
API_KEY = "your_coinmarketcap_api_key"
BITCOIN_THRESHOLD = 30000  # Price alert threshold in USD
IFTTT_EVENT_NAME_DROP = "bitcoin_price_drop"
IFTTT_EVENT_NAME_UPDATE = "bitcoin_price_update"
IFTTT_KEY = "your_ifttt_webhook_key"
▶️ Usage
Run the script to start monitoring Bitcoin prices:

bash
Copy
Edit
python bitcoin_notifier.py
The script will:

Fetch live Bitcoin prices from CoinMarketCap

Check if the price is below your threshold (send emergency alert if so)

Send regular updates via your IFTTT applet

🔮 Extending
Change the CoinMarketCap API endpoint to monitor other cryptocurrencies

Add more IFTTT applets for different notification types

Integrate with Slack, Discord, or other services supported by IFTTT

📜 License
This project is licensed under the MIT License. See the LICENSE file for details.

If you’d like, I can also add an ASCII diagram to visually explain the workflow between Python → IFTTT → Notifications so the README is more engaging.
Do you want me to include that?









Ask ChatGPT

