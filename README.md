# QR-Based Tracking System – AppSheet App

## 📌 Overview

The **PISU QR-Based Tracking System** is an AppSheet-powered application that streamlines the borrowing and returning process for assets and equipment. Using QR code technology and real-time integration with Google Sheets, it provides a simple yet powerful solution for tracking item movement, reducing losses, and improving accountability.

## ✨ Features

* 🔍 **QR Code Scanning:** Quickly scan item codes for fast borrowing/returning
* 📥 **Borrow & Return Logs:** Record every transaction with user, timestamp, and purpose
* 📊 **Google Sheets Integration:** Auto-logs activity to a connected Google Sheet database
* 📒 **History/Audit Trail:** View full transaction history per item
* 📱 **Mobile & Web Ready:** Accessible from any device using AppSheet platform

## 🧱 How It Works

1. **Items are tagged** with unique QR codes.
2. Users **scan the QR code** using the app to borrow or return an item.
3. App captures: ItemID, Item Name, User Name, Status (Borrow/Return), Timestamp, and Purpose.
4. Transaction is **saved to a Google Sheet** for monitoring and reporting.

## 📂 Project Structure

```
└── Google Sheets
    ├── Items           → Master list of all trackable items
    ├── Users           → (Optional) User directory
    └── Logs            → Borrow/Return transaction logs
```

## ⚙️ Setup Instructions

1. Create a Google Sheet with three tabs: `Items`, `Logs`, and optionally `Users`.
2. Populate the **Items** tab with item details (ID, Name, etc.).
3. In AppSheet, **create a new app from Google Sheets**, selecting your sheet.
4. Enable **QR Code scanning** on the ItemID field of the Logs table.
5. Customize forms for *Borrow* and *Return*.
6. Deploy the app and distribute to your users.

## 💡 Tips

* Use a label in `Items` for clearer display during scans.
* Protect your Logs Sheet from manual edits.
* Schedule AppSheet email reports for daily or weekly transaction summaries.

## 📄 License

This project is licensed under the MIT License — see the `LICENSE` file for details.

## 🙌 Contribution Guidelines

Have suggestions or improvements? Feel free to fork the repository and create a pull request.

---

Made with ❤️ using **AppSheet** and **Google Workspace**.
