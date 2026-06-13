Dera Banquet Hall – Quote Generator
Overview
A professional, web-based quote generator designed specifically for Dera Banquet Hall. This tool allows you to create, manage, and export detailed event quotations with automatic calculations, price list management, and PDF generation.

Features
Quote Management
Dynamic Quote Generation – Auto-generates unique quote numbers with random 4-digit codes

Auto-Save – Automatically saves your progress locally; restores last quote on page reload

Client Information – Store client name, phone, and email

Event Details – Capture event type, date, access/tear down times, guest count, and hall name

Notes Section – Add special requests or additional information

Line Items Management
Dual Item Categories – Automatically separates items into "Hall Services Package" (included items) and "Extra Services" (paid add-ons)

Custom Item Creation – Add any item with custom name, price, and quantity

Per-Hour Pricing – Toggle items to be billed by the hour with adjustable hours

Pre-loaded Price List – Comes with 50+ predefined items across categories:

Hall Rental (6-12 hour options)

Hall Equipment (sound system, tables, chairs, stage, bar, etc.)

Cleaning, Décor, Furniture

Games, LED Screens, Sound System rentals

DJ & Tech services, Staff

Item Deletion – Remove any line item as needed

Financial Calculations
Subtotal – Automatically sums all line items

Discount (%) – Apply percentage discount to subtotal

Tax/GST (%) – Add applicable taxes

Security Deposit – Set refundable deposit amount (default: $2,000)

Initial Deposit – Set upfront payment amount (default: $2,000)

Total Amount Due – Automatically calculates: (Subtotal - Discount + Tax) + Security Deposit

Per Person Cost – Automatically calculates total after discount divided by guest count

Payment Schedule (Auto-calculated)
Initial Deposit Due – Due on quote date

Security Deposit Due – Due on quote date (same as initial deposit)

Remaining Balance Due – Due 30 days before event date

Remaining Balance Amount – Total Due minus Security Deposit minus Initial Deposit

Price List Editor
View/Edit All Items – Modify item names and prices

Add Custom Items – Create new items with custom categories

Delete Items – Remove items from the price list

Persistent Storage – Changes save automatically to browser localStorage

PDF Export
Professional Layout – 2-page maximum, compact design

Hall Services Package – Shows package total and included items list

Extra Services Table – Detailed breakdown with unit price, quantity, and amount

Per Person Cost & After Discount – Highlighted in colored boxes

Payment Summary – Subtotal, discount, tax, security deposit

Payment Schedule – Due dates for all payments

Terms & Signature Lines – Client signature and authorized by fields

File Naming – Auto-names PDF as Dera-Quote-[Quote#]-[ClientName].pdf

Installation
Save the HTML file – Copy the complete HTML code into a file named index.html (or any name ending in .html)

Open in Browser – Double-click the file to open in any modern web browser (Chrome, Firefox, Edge, Safari)

No Server Required – Works entirely offline; all data is stored locally in your browser

Usage Guide
Creating a Quote
Quote Details Tab (default view)

Quote # auto-generates (e.g., Q-2026-1234)

Quote Date defaults to today

Fill Client Information

Enter client name, phone, email

Fill Event Details

Event type, date, access time, tear down time, guest count, hall name

Add any special notes

Add Line Items

Click "+ Add Item" to add a new row

Select from dropdown (preloaded price list) or type custom name

Enter price, quantity

Toggle "Per Hour?" switch and enter hours if applicable

Row total calculates automatically

Adjust Financial Settings

Set discount percentage (if any)

Set tax/GST percentage

Adjust security deposit and initial deposit as needed

Save or Export

Click "Save Quote" – stores in browser

Click "Download PDF" – generates professional PDF quotation

Managing Price List
Click the "Price List" tab at the top

Edit any item name or price directly in the fields

Click "+ Add Item" to create a new custom item

Click "Save Changes" to persist all modifications

Clearing a Quote
Click "Clear Quote" – resets all fields and generates a new random quote number

Keyboard Shortcuts & Tips
Auto-Save – Any input change automatically saves to localStorage

Quote Restoration – Refreshing the page restores the last unsaved quote

Custom Items – If you type a custom name not in the dropdown, it will be treated as an Extra Service

Hall Services Detection – Items with keywords like "hall rental", "tables", "chairs", "stage", "bar", etc., automatically move to the Hall Services Package section in PDF

File Structure
text
dera-quote-generator/
├── index.html          # Complete application (HTML, CSS, JavaScript)
└── README.md           # This file
Dependencies (CDN-hosted)
jsPDF – PDF generation library

jspdf-autotable – Table generation for PDFs

Google Fonts – Playfair Display & DM Sans fonts

All dependencies are loaded via CDN; an internet connection is required for first load. After that, the page can be used offline (except for fonts).

Browser Compatibility
Chrome (recommended)

Firefox

Edge

Safari (latest versions)

Data Storage
All quotes and price list data are stored in localStorage

Data persists between browser sessions

Clearing browser data will remove saved quotes and price list customizations

Customization
Changing Default Values
In the DOMContentLoaded initialization section, modify:

javascript
document.getElementById('t-deposit').value = 2000;  // Change default security deposit
document.getElementById('t-initial').value = 2000;  // Change default initial deposit
Modifying Hall Keywords
Update the hallKeywords array in the generatePDF() function:

javascript
const hallKeywords = ['hall rental', 'bar', 'your keyword here', ...];
Changing Date Format in PDF
Modify the formatDate() function to change date display style.

Troubleshooting
Issue	Solution
PDF doesn't download	Check browser console for errors; ensure all items have valid prices
Per person price seems wrong	Verify guest count is entered correctly
Items not showing in correct sections	Check item names against hallKeywords array
Saved quote not restoring	Check if localStorage is enabled; clear browser cache
Layout issues in PDF	Reduce number of items or adjust font sizes in generatePDF()
Support
For modifications or feature requests, edit the JavaScript functions:

generatePDF() – PDF layout and formatting

getQuoteData() / loadQuote() – Save/load functionality

recalcTotals() – Financial calculations

updateDueDates() – Payment schedule logic

Version History
v2.0 – Current version

Two-page PDF restriction

Per person cost calculation

Auto-generated random quote numbers

Hall Services vs Extra Services separation

Payment schedule with 30-day balance due

Compact layout with reduced font sizes

License
Internal use for Dera Banquet Hall only.
