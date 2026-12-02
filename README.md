# ✨ Animated Contact Form

A modern, minimal & fully animated contact form built with pure **HTML, CSS, and JavaScript** - no frameworks, no dependencies. Just one file, ready to use.

<p align="center">
  <img width="1366" height="637" alt="image" src="https://github.com/user-attachments/assets/77ca3fb1-6e93-4d4b-af97-aac898c90f37" />

</p>

## 🚀 Live Demo

> 🔗 [View Live Demo](https://khdxsohee.web.app/projects/contact-form.html)

## ✨ Features

- 🎬 Smooth **card entrance animation** (fade + slide up)
- 🏷️ **Floating labels** that animate on focus & typing
- 📏 **Animated underline** that expands from center on focus
- 💧 **Ripple effect** on button click
- ⏳ **Loading spinner** state on submit
- ✅ Animated **SVG checkmark** success message
- ❌ **Inline validation** with error shake animation
- 🌊 Floating **gradient background blobs**
- 📱 Fully **responsive** (mobile-friendly)
- ♿ Supports `prefers-reduced-motion` for accessibility
- 🚫 Zero dependencies - pure vanilla JS

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| HTML5 | Structure |
| CSS3 | Animations & styling |
| JavaScript (Vanilla) | Validation & interactions |
| Google Fonts (Inter) | Typography |

## 📦 Getting Started

### Prerequisites
All you need is a browser - no installation required.

### Installation

1. Clone the repository:
```bash
git clone https://github.com/khdxsohee/animated-contact-form.git
```

2. Navigate to the project folder:
```bash
cd animated-contact-form
```

3. Open `contact-form.html` in your browser:
```bash
# or just double-click the file
open contact-form.html
```

## ⚙️ Connecting a Real Backend

The form currently simulates submission. To make it functional, replace the `setTimeout` block in the submit handler with one of these options:

**Option 1 - Formspree (easiest):**
```js
fetch("https://formspree.io/f/YOUR_FORM_ID", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    name: name.value,
    email: email.value,
    message: message.value,
  }),
}).then(() => showSuccess());
```

**Option 2 - EmailJS:** Follow the [EmailJS docs](https://www.emailjs.com/docs/) and call `emailjs.send()` inside the submit handler.

**Option 3 - Your own API:** Point the `fetch` to your backend endpoint (e.g., `/api/contact`).

## 📁 Project Structure

```
animated-contact-form/
├── contact-form.html      # Full app (HTML + CSS + JS in one file)
├── assets/
│   └── screenshot.png
└── README.md
```

## 🤝 Contributing

Contributions are welcome! Feel free to:
1. Fork the repository
2. Create a new branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add new feature'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

## 👤 Author

**khdxsohee**
- GitHub: [@khdxsohee](https://github.com/khdxsohee)

---

⭐ If you found this project useful, consider giving it a star!


