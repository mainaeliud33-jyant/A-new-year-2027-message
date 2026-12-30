🎉 New Year 2027 WhatsApp Greeting & Countdown

A lightweight, mobile-friendly web tool that tracks the remaining hours to New Year 2027 in real time, auto-generates a personalized New Year greeting, and lets recipients forward the wish with their own name in one click.

🔗 Live Demo

Open the app on your phone or browser:
https://mainaeliud33-jyant.github.io/A-new-year-2027-message/

✨ Features

• Live New Year Countdown: Tracks the exact hours, minutes, and seconds remaining until January 1, 2027, and embeds the live countdown directly inside the message.
• One-Step Personalization: Users simply type their name into a single input box to generate a ready-to-send greeting preview.
• Viral Forwarding Loop (?from= URL Parameter): Every sent message includes a shareable link tagged with the sender's name (?from=Name). When a recipient opens the link, the page greets them with who sent the wish and lets them enter their own name to pass it forward.
• Direct WhatsApp Integration: Uses WhatsApp's official share endpoint (api.whatsapp.com/send) to launch the WhatsApp contact/group picker on both mobile devices and desktop browsers with zero backend required.

🛠️ Tech Stack

• HTML5 — Semantic structure
• CSS3 — Responsive, card-based mobile UI
• Vanilla JavaScript — Live countdown timer, URLSearchParams referral tracking, and dynamic WhatsApp link generation
• GitHub Pages — Static hosting

🚀 How to Run or Customize Locally

1. Clone the repository:bash
git clone https://github.com/mainaeliud33-jyant/A-new-year-2027-message.git
cd A-new-year-2027-message
Use code with caution.
2. Open in your browser:
Double-click index.html to run it directly in any browser—no dependencies or build tools required.
3. Customize the message or target date:
	• Open index.html and edit targetDate inside the <script> tag to point to any future celebration or event.
	• Update the message variable to customize the greeting text while keeping ${hoursRemaining} and ${displayName} in place.

📁 Project Structure

text
A-new-year-2027-message/
├── index.html      # Complete single-file UI, countdown timer, and WhatsApp share logic
└── README.md       # Project documentation
Use code with caution.
