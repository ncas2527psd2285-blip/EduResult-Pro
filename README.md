# EduResult Pro

EduResult Pro is an enterprise-grade, bulk academic result verification and audit application designed for **Class In-Charges, Department Staff, and College Administration**. It allows users to upload class result spreadsheets, securely run live validation against the college database/university mainframe, and instantly generate downloadable audited report documents.

## Key Features

1. **Role-Based Authentication**: Custom mock profiles for Dr. Catherine Vance (Admin), Prof. Arthur Pendelton (Staff), and Sarah Jenkins (Coordinator).
2. **Simplified Dashboard**: Informative home feed tracking the last verification cycle, date, and spreadsheet.
3. **Robust Excel Parsing & Validation**: Real-time checking of Excel `.xlsx` spreadsheets for duplicate identifiers, invalid register numbers, formatting errors, and missing metrics before launching the verification process.
4. **Live Verification Streams**: A terminal console log streaming verified student aggregate records (PASS/FAIL/ABSENT) in real-time, completed with percentage trackers and elapsed/remaining duration.
5. **Audited Preview & Export**: Responsive tables highlighting successfully verified and flagged records with complete remarks, and instant Excel downloads for either full audit ledgers or discrepancy-only reports.

## Tech Stack

- **Frontend**: React 18/19, TypeScript, Vite, Tailwind CSS, Lucide icons, SheetJS (`xlsx`)
- **Backend**: Node.js, Express, tsx, esbuild
- **Persistence**: File-based local JSON data storage

## Development

To run the application locally:

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The server will boot on `http://localhost:3000`.
