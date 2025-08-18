# MailShield – Email Validator  

MailShield is a **responsive web application** that validates email addresses in real-time using the **EmailValidation.io API**.  
It provides instant feedback on email deliverability, domain status, and overall validity to ensure your business communications remain secure and reliable.  

---

## 🚀 Features
- ✅ **Real-time email validation** using [EmailValidation.io](https://emailvalidation.io/) API  
- 📱 **Responsive design** (mobile-friendly using Bootstrap)  
- 🎨 **Modern UI styling** with custom CSS and Google Fonts  
- ⚡ **Instant results** displayed dynamically without page reload  
- 🔒 Helps detect **disposable, role-based, invalid, and free email addresses**  

---

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3, Bootstrap 4  
- **Scripting:** JavaScript (ES6)  
- **API:** [EmailValidation.io API](https://emailvalidation.io/)  
- **Icons & Fonts:** FontAwesome, Google Fonts  

---

---

## ⚙️ Installation & Setup
1. **Clone the repository**  
   ```bash
   git clone https://github.com/yourusername/MailShield.git
   cd MailShield

2. Open the project
   Simply open index.html in your browser.

3. API Key Setup

  Get a free API key from EmailValidation.io.
  Replace the placeholder key inside index.js:
  let key = "YOUR_API_KEY_HERE"
  
  📊 Example API Response
{
  "email": "pariverma1804@gmail.com",
  "score": 0.64,
  "state": "deliverable",
  "domain": "gmail.com",
  "reason": "valid_mailbox",
  "mx_found": true,
  "disposable": false,
  "smtp_check": true,
  "format_valid": true
}


💡 How It Works
User enters an email in the input field.
On clicking Submit, a fetch request is sent to the EmailValidation.io API.
The results (validity, domain, MX records, etc.) are displayed dynamically in the results container.

📌 Future Enhancements
Add bulk email validation support.
Export validation results to CSV/Excel.
Dark/Light mode toggle.
Display email reputation score visualization.
  
