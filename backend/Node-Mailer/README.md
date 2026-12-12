# Nodemailer – Complete Learning Guide

## 1. Nodemailer Kya Hai?

**Nodemailer** Node.js ki ek popular library hai jo applications se emails send karne ke liye use hoti hai.

Agar hum apni web application mein contact form, registration, password reset ya order confirmation system banana chahte hain to Nodemailer use kar sakte hain.

Nodemailer SMTP servers aur doosre supported email transport mechanisms ke zariye emails send karta hai.

### Nodemailer Se Kya Kar Sakte Hain?

- Contact form emails send karna.
- Welcome emails send karna.
- Password reset emails send karna.
- OTP verification emails send karna.
- Order confirmation emails send karna.
- HTML email templates send karna.
- PDF aur images attachments mein send karna.
- Multiple recipients ko emails send karna.
- CC aur BCC support.
- Email delivery configuration manage karna.

### Example Workflow

Suppose user website par contact form submit karta hai.

```text
User
 |
 v
Contact Form
 |
 v
Backend API
 |
 v
Nodemailer
 |
 v
SMTP Server
 |
 v
Admin Email Inbox
```

---

# 2. Nodemailer Install Karna

Node.js project mein Nodemailer install karein:

```bash
npm install nodemailer
```

TypeScript project mein types install karein:

```bash
npm install -D @types/nodemailer
```

Environment variables manage karne ke liye:

```bash
npm install dotenv
```

### Verify Installation

```bash
npm list nodemailer
```

---

# 3. Basic Nodemailer Setup

Sab se pehle ek transporter create karte hain.

Transporter email sending configuration manage karta hai.

### Project Structure

```text
email-project/
│
├── src/
│   ├── config/
│   │   └── mail.ts
│   │
│   ├── services/
│   │   └── email.service.ts
│   │
│   ├── controllers/
│   │   └── contact.controller.ts
│   │
│   ├── routes/
│   │   └── contact.routes.ts
│   │
│   └── server.ts
│
├── .env
├── .gitignore
└── package.json
```

### Basic Example

```javascript
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport({
  host: "smtp.example.com",
  port: 587,
  secure: false,

  auth: {
    user: "your-email@example.com",
    pass: "your-password",
  },
});
```

Yahan:

- `host`: SMTP server address.
- `port`: SMTP port.
- `secure`: TLS connection configuration.
- `auth.user`: SMTP username.
- `auth.pass`: SMTP password ya provider-generated credential.

Production mein credentials environment variables se read karein.

---

# 4. SMTP Kya Hai?

SMTP ka full form **Simple Mail Transfer Protocol** hai.

Ye email send karne ke liye use hone wala communication protocol hai.

Nodemailer SMTP server ke saath connection establish karke email deliver karne ki request send karta hai.

### Common SMTP Ports

| Port | Purpose |
|---|---|
| 25 | Traditional SMTP |
| 465 | SMTP over implicit TLS |
| 587 | SMTP submission with STARTTLS |
| 2525 | Alternative submission port, provider-dependent |

### secure Option

Port 465:

```javascript
secure: true
```

Port 587:

```javascript
secure: false
```

Port 587 par connection STARTTLS ke through encrypted ho sakta hai.

---

# 5. Environment Variables Configure Karna

Project root mein `.env` file create karein:

```env
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-email@example.com
SMTP_PASS=your-smtp-password

CONTACT_TO=admin@example.com
```

`.gitignore` mein:

```gitignore
node_modules
.env
.env.local
```

### Environment Variables Read Karna

```javascript
require("dotenv").config();

const smtpUser = process.env.SMTP_USER;
const smtpPass = process.env.SMTP_PASS;
```

Sensitive credentials ko source code mein hardcode nahi karna chahiye.

---

# 6. Nodemailer Transporter Configuration

Ek reusable transporter create karein.

`src/config/mail.js`

```javascript
const nodemailer = require("nodemailer");

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: Number(process.env.SMTP_PORT),
  secure: Number(process.env.SMTP_PORT) === 465,

  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

module.exports = transporter;
```

Ab isi transporter ko application ke different services mein reuse kar sakte hain.

---

# 7. Simple Email Send Karna

`src/services/email.service.js`

```javascript
const transporter = require("../config/mail");

async function sendEmail() {
  const info = await transporter.sendMail({
    from: process.env.SMTP_USER,
    to: "user@example.com",
    subject: "Welcome to Our Application",
    text: "Thank you for joining our application.",
  });

  console.log("Message sent:", info.messageId);

  return info;
}

module.exports = { sendEmail };
```

### sendMail() Important Properties

| Property | Purpose |
|---|---|
| from | Sender email |
| to | Receiver email |
| cc | Carbon Copy |
| bcc | Blind Carbon Copy |
| subject | Email subject |
| text | Plain text content |
| html | HTML email content |
| attachments | Files attach karne ke liye |
| replyTo | Reply address |
| headers | Custom email headers |

---

# 8. HTML Email Send Karna

Nodemailer HTML emails support karta hai.

```javascript
const transporter = require("../config/mail");

async function sendWelcomeEmail(email, name) {
  await transporter.sendMail({
    from: process.env.SMTP_USER,
    to: email,
    subject: "Welcome to Our Platform",

    html: `
      <!DOCTYPE html>
      <html>
        <body>
          <h1>Welcome, ${name}!</h1>

          <p>
            Thank you for registering
            with our application.
          </p>

          <a href="https://example.com">
            Visit Website
          </a>
        </body>
      </html>
    `,
  });
}
```

**Important:** User-provided values ko HTML mein directly insert na karein. HTML escaping use karein taake HTML injection se protection ho.

---

# 9. Plain Text vs HTML Email

Nodemailer dono formats support karta hai.

### Plain Text

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,
  to: "user@example.com",
  subject: "Account Created",
  text: "Your account has been created successfully.",
});
```

### HTML

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,
  to: "user@example.com",
  subject: "Account Created",
  html: `
    <h1>Account Created</h1>
    <p>Your account has been created successfully.</p>
  `,
});
```

### Dono Formats Ek Saath

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,
  to: "user@example.com",
  subject: "Account Created",

  text: "Your account has been created successfully.",

  html: `
    <h1>Account Created</h1>
    <p>Your account has been created successfully.</p>
  `,
});
```

Email clients HTML support na karein to plain text alternative useful hota hai.

---

# 10. Email Attachments

Nodemailer attachments ke zariye PDF, images aur doosri files send kar sakta hai.

### Local PDF Attach Karna

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,
  to: "user@example.com",
  subject: "Your Invoice",

  text: "Please find your invoice attached.",

  attachments: [
    {
      filename: "invoice.pdf",
      path: "./uploads/invoice.pdf",
    },
  ],
});
```

### Image Attach Karna

```javascript
attachments: [
  {
    filename: "logo.png",
    path: "./public/logo.png",
  },
]
```

### Buffer Attach Karna

```javascript
attachments: [
  {
    filename: "document.pdf",
    content: pdfBuffer,
    contentType: "application/pdf",
  },
]
```

### Multiple Attachments

```javascript
attachments: [
  {
    filename: "invoice.pdf",
    path: "./uploads/invoice.pdf",
  },
  {
    filename: "document.docx",
    path: "./uploads/document.docx",
  },
]
```

User-uploaded files ke liye file size, MIME type aur actual file content validate karein.

---

# 11. Gmail SMTP Configuration

Agar Gmail account se emails send karni hon to Gmail SMTP configure kar sakte hain.

### Gmail SMTP Details

```text
SMTP Host: smtp.gmail.com
Port: 587
Security: STARTTLS
```

Alternative:

```text
SMTP Host: smtp.gmail.com
Port: 465
Security: TLS
```

### Environment Variables

```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=yourgmail@gmail.com
SMTP_PASS=your-google-app-password
```

### Transporter

```javascript
const transporter = nodemailer.createTransport({
  host: "smtp.gmail.com",
  port: 587,
  secure: false,

  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});
```

**Important:** Gmail ke liye normal account password use karna generally supported nahi hota. Eligible accounts par 2-Step Verification enable karke App Password use kiya ja sakta hai. Google Workspace accounts mein administrator policies bhi apply ho sakti hain.

---

# 12. Contact Form Email System

Ye real-world applications mein Nodemailer ka common use case hai.

Suppose user website ke contact form mein ye information submit karta hai:

```json
{
  "name": "Hassan",
  "email": "hassan@example.com",
  "subject": "Website Development",
  "message": "I need a website for my business."
}
```

Backend user ki information admin email par send karega.

### Contact Service

`src/services/contact.service.js`

```javascript
const transporter = require("../config/mail");

async function sendContactEmail(data) {
  const { name, email, subject, message } = data;

  const info = await transporter.sendMail({
    from: process.env.SMTP_USER,

    to: process.env.CONTACT_TO,

    replyTo: email,

    subject: `New Contact Form: ${subject}`,

    text: `
      Name: ${name}
      Email: ${email}
      Subject: ${subject}

      Message:
      ${message}
    `,

    html: `
      <h2>New Contact Form Submission</h2>

      <p><strong>Name:</strong> ${name}</p>

      <p><strong>Email:</strong> ${email}</p>

      <p><strong>Subject:</strong> ${subject}</p>

      <p><strong>Message:</strong></p>

      <p>${message}</p>
    `,
  });

  return info;
}

module.exports = { sendContactEmail };
```

Production mein `name`, `subject` aur `message` ko HTML-escape karna zaroori hai.

### Important: replyTo

`replyTo` ka use karne se admin email ka reply user ke email address par ja sakta hai.

User ke email ko `from` mein set karne ke bajaye `replyTo` use karna chahiye, kyun ke SMTP provider sender identity verify kar sakta hai.

---

# 13. Express.js Integration

Agar backend Express.js use karta hai to Nodemailer ko route ke saath integrate kar sakte hain.

### Install

```bash
npm install express nodemailer dotenv
```

### Server Example

```javascript
const express = require("express");
const dotenv = require("dotenv");

const { sendContactEmail } = require("./services/contact.service");

dotenv.config();

const app = express();

app.use(express.json());

app.post("/api/contact", async (req, res) => {
  try {
    const {
      name,
      email,
      subject,
      message,
    } = req.body;

    if (!name || !email || !message) {
      return res.status(400).json({
        success: false,
        message: "Required fields are missing.",
      });
    }

    await sendContactEmail({
      name,
      email,
      subject,
      message,
    });

    return res.status(200).json({
      success: true,
      message: "Email sent successfully.",
    });

  } catch (error) {
    console.error("Email error:", error);

    return res.status(500).json({
      success: false,
      message: "Unable to send email.",
    });
  }
});

app.listen(3000, () => {
  console.log("Server running on port 3000");
});
```

Production mein request validation, email format validation aur rate limiting bhi implement karein.

---

# 14. TypeScript Integration

TypeScript projects mein Nodemailer use karna bhi simple hai.

### Install

```bash
npm install nodemailer
npm install -D @types/nodemailer
```

### mail.ts

```typescript
import nodemailer from "nodemailer";

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: Number(process.env.SMTP_PORT),
  secure: Number(process.env.SMTP_PORT) === 465,

  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

export default transporter;
```

### email.service.ts

```typescript
import transporter from "../config/mail";

interface EmailOptions {
  to: string;
  subject: string;
  text?: string;
  html?: string;
}

export async function sendEmail(
  options: EmailOptions
) {
  const info = await transporter.sendMail({
    from: process.env.SMTP_USER,
    to: options.to,
    subject: options.subject,
    text: options.text,
    html: options.html,
  });

  return info;
}
```

### Usage

```typescript
await sendEmail({
  to: "user@example.com",
  subject: "Welcome",
  text: "Welcome to our platform!",
});
```

---

# 15. Hono.js Integration

Agar backend Hono.js use karta hai to Nodemailer ko service ke andar use kar sakte hain.

### Install

```bash
npm install hono nodemailer
npm install -D @types/nodemailer
```

### Project Structure

```text
src/
│
├── config/
│   └── mail.ts
│
├── services/
│   └── email.service.ts
│
├── routes/
│   └── contact.routes.ts
│
└── index.ts
```

### email.service.ts

```typescript
import nodemailer from "nodemailer";

const transporter = nodemailer.createTransport({
  host: process.env.SMTP_HOST,
  port: Number(process.env.SMTP_PORT),
  secure: Number(process.env.SMTP_PORT) === 465,

  auth: {
    user: process.env.SMTP_USER,
    pass: process.env.SMTP_PASS,
  },
});

export async function sendContactEmail(data: {
  name: string;
  email: string;
  message: string;
}) {
  return transporter.sendMail({
    from: process.env.SMTP_USER,
    to: process.env.CONTACT_TO,
    replyTo: data.email,
    subject: "New Contact Form Submission",

    text: `
      Name: ${data.name}
      Email: ${data.email}
      Message: ${data.message}
    `,
  });
}
```

### contact.routes.ts

```typescript
import { Hono } from "hono";
import { sendContactEmail } from "../services/email.service";

const contactRoutes = new Hono();

contactRoutes.post("/", async (c) => {
  try {
    const body = await c.req.json();

    if (
      !body.name ||
      !body.email ||
      !body.message
    ) {
      return c.json({
        success: false,
        message: "Required fields are missing.",
      }, 400);
    }

    await sendContactEmail(body);

    return c.json({
      success: true,
      message: "Email sent successfully.",
    });

  } catch (error) {
    console.error(error);

    return c.json({
      success: false,
      message: "Email could not be sent.",
    }, 500);
  }
});

export default contactRoutes;
```

### index.ts

```typescript
import { Hono } from "hono";
import contactRoutes from "./routes/contact.routes";

const app = new Hono();

app.route("/api/contact", contactRoutes);

export default app;
```

**Note:** Ye example Node.js-compatible Hono runtime ke liye hai. Cloudflare Workers jaise runtimes mein Node.js APIs aur SMTP networking ki compatibility alag ho sakti hai. Aise environment mein supported email delivery provider/API use karein.

---

# 16. Email Verification System

Registration ke waqt user ko verification email send kar sakte hain.

### Workflow

```text
User Registration
       |
       v
Generate Verification Token
       |
       v
Save Token in Database
       |
       v
Send Verification Email
       |
       v
User Clicks Link
       |
       v
Verify Token
       |
       v
Activate Account
```

### Email Example

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,
  to: user.email,
  subject: "Verify Your Email",

  html: `
    <h2>Email Verification</h2>

    <p>Please verify your email address.</p>

    <a href="https://example.com/verify?token=${token}">
      Verify Email
    </a>
  `,
});
```

**Security:**

- Random, cryptographically secure token generate karein.
- Token ko database mein securely store karein.
- Token ki expiration set karein.
- Token ko single-use banayein.
- Verification endpoint par token validate karein.
- Token ko logs mein expose na karein.

---

# 17. Password Reset Email

Password reset functionality mein Nodemailer use ho sakta hai.

### Workflow

```text
User Requests Password Reset
           |
           v
Generate Secure Token
           |
           v
Save Hashed Token
           |
           v
Send Reset Email
           |
           v
User Opens Reset Link
           |
           v
Validate Token
           |
           v
Update Password
```

### Email Example

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,
  to: user.email,
  subject: "Reset Your Password",

  html: `
    <h2>Password Reset Request</h2>

    <p>Click below to reset your password.</p>

    <a href="https://example.com/reset-password?token=${token}">
      Reset Password
    </a>
  `,
});
```

Password reset token ko short expiration deni chahiye aur database mein hashed form mein store karna behtar hai.

---

# 18. Multiple Recipients

Nodemailer multiple recipients ko support karta hai.

```javascript
await transporter.sendMail({
  from: process.env.SMTP_USER,

  to: [
    "user1@example.com",
    "user2@example.com",
  ],

  subject: "Important Notification",

  text: "This is an important notification.",
});
```

### CC

```javascript
cc: "manager@example.com"
```

### BCC

```javascript
bcc: "admin@example.com"
```

BCC recipients doosre recipients ko visible nahi hote.

---

# 19. Email Templates

Professional applications mein email HTML ko business logic se separate rakhna chahiye.

Example:

```text
src/
│
├── templates/
│   ├── welcome.html
│   ├── contact.html
│   ├── reset-password.html
│   └── verification.html
│
├── services/
│   └── email.service.ts
│
└── config/
    └── mail.ts
```

Template engines bhi use kar sakte hain:

- Handlebars
- EJS
- Pug

### Handlebars Install

```bash
npm install handlebars
```

Email template ko variables ke saath render karke Nodemailer ke `html` option mein pass kar sakte hain.

---

# 20. verify() – SMTP Connection Test

Nodemailer transporter mein `verify()` method available hai.

Is se SMTP connection aur authentication configuration test ki ja sakti hai.

```javascript
transporter.verify((error, success) => {
  if (error) {
    console.error("SMTP connection failed:", error);
  } else {
    console.log("SMTP server is ready.");
  }
});
```

Async version:

```javascript
try {
  await transporter.verify();

  console.log("SMTP connection successful.");
} catch (error) {
  console.error("SMTP error:", error);
}
```

`verify()` successful hone ka matlab ye nahi ke har email recipient tak zaroor deliver hogi.

---

# 21. Error Handling

Email send karte waqt different errors aa sakte hain.

### Common Errors

| Error | Possible Reason |
|---|---|
| Invalid login | Incorrect credentials |
| Connection timeout | SMTP server unreachable |
| ECONNECTION | Connection failed |
| EAUTH | Authentication failed |
| No recipients defined | `to` missing hai |
| Message rejected | SMTP provider ne reject kiya |
| Invalid address | Incorrect email format |

### Error Handling Example

```javascript
try {
  const info = await transporter.sendMail({
    from: process.env.SMTP_USER,
    to: "user@example.com",
    subject: "Test Email",
    text: "Testing Nodemailer",
  });

  console.log("Email sent:", info.messageId);

} catch (error) {
  console.error("Email sending failed:", error);
}
```

Production mein detailed SMTP errors ko logs mein securely handle karein aur client ko internal credentials ya technical details expose na karein.

---

# 22. Email Deliverability

Email send karna aur inbox mein successfully deliver hona do different cheezein hain.

Email deliverability improve karne ke liye:

### SPF

SPF define karta hai ke kaun se mail servers aapke domain ki taraf se emails send kar sakte hain.

### DKIM

DKIM outgoing emails ko cryptographic signature provide karta hai.

### DMARC

DMARC email authentication policies aur reporting define karta hai.

### Additional Practices

- Verified sender domain use karein.
- Proper sender identity configure karein.
- Bounce handling implement karein.
- Spam complaints monitor karein.
- Unwanted bulk emails send na karein.
- Email content aur sending reputation maintain karein.

---

# 23. Security Best Practices

1. SMTP credentials `.env` mein rakhein.
2. `.env` ko GitHub par push na karein.
3. User input validate karein.
4. HTML content escape karein.
5. Contact forms par rate limiting lagayein.
6. CAPTCHA ya bot protection consider karein.
7. Email attachments validate karein.
8. File size limit enforce karein.
9. User input ko email headers mein directly insert na karein.
10. Email sending errors securely log karein.
11. Verified sender address use karein.
12. Production mein proper email provider configure karein.

---

# 24. Nodemailer vs Email Services

Nodemailer email sending library hai, jabke SMTP providers aur email delivery platforms actual email infrastructure provide karte hain.

| Technology | Purpose |
|---|---|
| Nodemailer | Node.js email sending library |
| Gmail SMTP | Gmail email sending infrastructure |
| Amazon SES | AWS email delivery service |
| SendGrid | Email delivery platform |
| Mailgun | Email delivery platform |
| Postmark | Transactional email service |
| Resend | Developer-focused email service |

Nodemailer ko SMTP-supported provider ke saath integrate kiya ja sakta hai.

---

# 25. Production Email Architecture

Real-world application mein email system ko separate service ke taur par organize karna useful hai.

```text
Frontend
   |
   v
Backend API
   |
   v
Validation
   |
   v
Email Service
   |
   v
Nodemailer
   |
   v
SMTP Provider
   |
   v
Recipient Inbox
```

High-volume applications mein queue-based architecture use kar sakte hain:

```text
Backend API
    |
    v
Message Queue
    |
    v
Email Worker
    |
    v
Nodemailer
    |
    v
SMTP Provider
```

Is se email sending ko background mein process kiya ja sakta hai aur API response fast reh sakta hai.

---

# 26. Practical Projects

Nodemailer practice karne ke liye ye projects build karein:

### Project 1: Contact Form

Technologies:
- React
- Node.js
- Express
- Nodemailer
- SMTP

Features:
- Contact form.
- Admin notification.
- Reply-to user email.
- Input validation.

### Project 2: Authentication Email System

Technologies:
- Node.js
- PostgreSQL
- Prisma
- Nodemailer
- JWT

Features:
- Welcome email.
- Email verification.
- Password reset.
- Secure verification tokens.

### Project 3: Order Notification System

Technologies:
- Node.js
- PostgreSQL
- Nodemailer
- SQS / BullMQ

Features:
- Order confirmation.
- Payment notification.
- Invoice attachment.
- Background email processing.

### Project 4: Document Submission System

Technologies:
- Next.js
- Hono.js
- Nodemailer
- S3
- PostgreSQL

Features:
- Contact form.
- PDF and document attachments.
- Admin email notification.
- Secure file validation.

---

# 27. Official Documentation

- Nodemailer Official Website: https://nodemailer.com/
- Nodemailer Documentation: https://nodemailer.com/
- SMTP Transport: https://nodemailer.com/smtp/
- Message Configuration: https://nodemailer.com/message/
- Attachments: https://nodemailer.com/message/attachments/
- Email Examples: https://nodemailer.com/message/
- Gmail Configuration: https://nodemailer.com/usage/using-gmail/
- Nodemailer GitHub: https://github.com/nodemailer/nodemailer

---

# Conclusion

Nodemailer Node.js applications mein email functionality implement karne ke liye useful library hai.

Isay contact forms, authentication systems, password reset, OTP verification, order notifications aur document submission systems mein use kiya ja sakta hai.

**Recommended Learning Order:**

```text
SMTP Fundamentals
       |
       v
Nodemailer Installation
       |
       v
Transporter Configuration
       |
       v
Send Basic Email
       |
       v
HTML Email Templates
       |
       v
Attachments
       |
       v
Contact Form Integration
       |
       v
Authentication Emails
       |
       v
Security & Error Handling
       |
       v
Production Email Architecture
```