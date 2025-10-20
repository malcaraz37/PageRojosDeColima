# Rojos de Colima - Ticket Booking Simulation

This is a **demo web application** for simulating ticket booking for "Rojos de Colima", a fictional ticket service. The project is built with **HTML, CSS, JavaScript, and Bootstrap 5**, with client-side storage using `localStorage`.

## Features

- **Ticket Search**
  - Select origin, destination, date, and number of passengers.
  - Validates input with custom pop-up modals for user-friendly error messages.
  
- **Ticket Reservation**
  - View reserved tickets in a table with details: passenger, route, date, time, and price.
  - Reprogram ticket time via a modal interface.
  - Cancel tickets directly from the table.

- **Payment Simulation**
  - Simulated credit card payment interface.
  - Live preview of card information as you type.
  - Confirmation modal with a timer and smooth fade-in effect.
  - Updates ticket status to "paid" in `localStorage`.

- **PDF Ticket Download**
  - Download tickets as **PDF files**.
  - Includes a **fake QR code** representing the ticket.

- **Responsive Design**
  - Works on desktop and mobile using Bootstrap 5.

## How to Use

1. Open `index.html` in your browser.
2. Search for tickets using the form.
3. Reserve and manage tickets in the "Boletos Reservados" page.
4. Simulate payment via `pago-demo.html`.
5. Download tickets as PDF files with QR codes.

## Technologies Used

- HTML5 & CSS3
- JavaScript (ES6)
- Bootstrap 5
- jsPDF (PDF generation)
- QRCode.js (QR code generation)

---

> ⚠️ **Note:** This is a demo project. No real payments are processed. All data is stored locally in the browser's `localStorage`.
