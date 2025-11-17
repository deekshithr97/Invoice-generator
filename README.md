# Invoice Generator

A simple, lightweight invoice generator web application built with HTML, CSS, and vanilla JavaScript. Create professional invoices with real-time preview and export them as PDF.

## Features

- **Real-time Preview**: See changes to your invoice instantly as you type
- **Editable Fields**: 
  - Company information (name, address, logo)
  - Client information (name, email, address)
  - Invoice details (invoice number, issue date, due date)
  - Line items (description, quantity, rate)
  - Notes and terms
- **Automatic Calculations**: Subtotal, tax, and total are calculated automatically
- **Logo Upload**: Add your company logo to invoices
- **Print/Export**: Download invoices as PDF with the "Download PDF" button
- **Responsive Design**: Works on desktop and mobile devices

## How to Use

1. **Clone or Download** the repository
2. **Open** `index.html` in your web browser
3. **Start Creating Invoices**:
   - Fill in your company details in the "Bill From" section
   - Add client information in the "Bill To" section
   - Customize invoice details (number, dates)
   - Add line items using the "Add Item" button
   - Upload your company logo using the file input
   - Add any notes or terms in the text area
4. **Preview** your invoice in real-time on the right side
5. **Download** as PDF by clicking the "Download PDF" button in the header

## Sections

### Bill From
- Company name and address (editable)
- Company logo upload

### Bill To
- Client name, email, and address (editable)

### Invoice Details
- Invoice number
- Issue date
- Due date

### Line Items
- Description of services/products
- Quantity
- Rate
- Automatic total calculation per line item
- Add or remove items as needed

### Notes & Totals
- Additional notes or terms
- Automatically calculated subtotal, tax, and total

## Technical Details

- **No Frameworks**: Built with pure HTML, CSS, and JavaScript
- **No Build Step**: Open directly in any modern browser
- **Single File**: All code is contained in `index.html` for easy deployment
- **Local Storage**: No data is sent to any server (all processing happens in your browser)

## Browser Support

Works in all modern browsers:
- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Printing/Exporting

To save your invoice as a PDF:
1. Click the "Download PDF" button in the header
2. Use your browser's print dialog
3. Select "Save as PDF" as the destination
4. Adjust print settings as needed (hide headers/footers for cleaner output)

## Customization

To customize the styling:
1. Edit the CSS in the `<style>` section of `index.html`
2. Modify colors by changing the CSS variables in the `:root` selector
3. Adjust layout by modifying the grid and flexbox properties

## License

This project is open source and available under the MIT License.