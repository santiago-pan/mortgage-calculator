# 🏠 What The Mortgage

**Annuity vs. Linear mortgage calculator for buying a home in the Netherlands.**

Compare the two most common Dutch mortgage types side by side and see the full 30-year picture: monthly payments, interest, the effect of the mortgage-interest tax deduction, all the extra purchase costs, and how buying compares with renting.

👉 **Live demo: [whathemortgage.com](https://whathemortgage.com/)**

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Vitest](https://img.shields.io/badge/tested_with-Vitest-6E9F18?logo=vitest&logoColor=white)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## ✨ Features

- **Annuity vs. Linear comparison**: full 360-month repayment schedules for both types, with gross and net totals for amounts repaid, interest, and total invested.
- **Dutch tax deduction**: applies the *hypotheekrenteaftrek* (mortgage-interest deduction) percentage to show net monthly costs.
- **Purchase costs**:
  - Calculated automatically: transfer tax, bank guarantee, and NHG (*Nationale Hypotheek Garantie*) fee.
  - Editable, and can be switched off: notary, valuation, financial advisor, real estate agent, and structural survey.
- **Loan figures**: required loan, total purchase cost, and loan-to-value ratio, based on your savings.
- **Rent vs. buy**: compares 30 years of rent with the cost of buying, including the break-even month for each mortgage type.
- **Overpayment simulator**: models a monthly extra repayment or a one-off lump sum and shows the months and interest saved.
- **Interest rate reference**: a rate table by fixed-rate period. Click a rate to use it in the calculator.
- **Charts**: interactive graph of both schedules over time (Recharts).
- **Shareable links**: inputs are stored in the URL query string, so a scenario can be bookmarked or shared.
- **Built-in glossary**: info tooltips explain Dutch mortgage terms.

## 🚀 Getting started

**Requirements:** Node.js `>= 22.19`

```bash
git clone https://github.com/santiago-pan/mortgage-calculator.git
cd mortgage-calculator
npm install
npm run dev
```

Then open the local URL that Vite prints (usually http://localhost:5173).

## 📜 Scripts

| Command              | Description                                 |
| -------------------- | ------------------------------------------- |
| `npm run dev`        | Start the Vite dev server with hot reload   |
| `npm run build`      | Type-check and build for production (`dist/`) |
| `npm run preview`    | Serve the production build locally          |
| `npm test`           | Run the test suite once (Vitest)            |
| `npm run test:watch` | Run tests in watch mode                     |
| `npm run lint`       | Lint the project with ESLint                |

## 🧮 How the calculations work

All the financial math lives in [`src/common/Formulas.tsx`](src/common/Formulas.tsx). It is written from scratch, with no finance libraries, and is independent of React:

- `PMT` / `IPMT` / `PPMT`: standard amortization primitives (the same as the spreadsheet functions).
- `calculateAnnuityData` / `calculateLinearData`: build the month-by-month schedule and the aggregate totals, and apply the tax deduction and any overpayments.
- `calgulateLoanFigures`: works out the required loan, the total purchase cost, and the loan-to-value ratio, including the NHG fee.

The NHG limit and fee are defined in [`src/common/constants.ts`](src/common/constants.ts). The math is covered by exact-value tests in [`src/common/__tests__/Formulas-test.tsx`](src/common/__tests__/Formulas-test.tsx).

## 🗂️ Project structure

```
src/
├── App.tsx               # App state, URL sync, tab layout
├── common/
│   ├── Formulas.tsx      # Calculation engine (pure functions)
│   ├── constants.ts      # NHG limit and fee
│   ├── glossary.ts       # Tooltip explanations
│   └── Types.tsx
└── components/
    ├── Mortgage.tsx      # Main inputs, results, rent vs. buy
    ├── Costs.tsx         # Purchase costs
    ├── Overpayment.tsx   # Overpayment simulator
    ├── Interest.tsx      # Interest rate reference table
    ├── DataTable.tsx     # Monthly schedule table
    ├── Graph.tsx         # Recharts line chart
    └── ...
```

## ☁️ Deployment (optional)

The site is a static build, so `dist/` can be hosted anywhere (Netlify, Vercel, GitHub Pages, S3, etc.).

The included `npm run deploy` script uploads the build to an S3 bucket and invalidates a CloudFront distribution. It needs a configured [AWS CLI](https://aws.amazon.com/cli/) and these environment variables:

```bash
export S3_BUCKET=your-bucket-name
export CLOUDFRONT_DISTRIBUTION_ID=YOUR_DISTRIBUTION_ID
export AWS_PROFILE=your-profile   # optional, uses the default profile if unset

npm run deploy
```

## 🤝 Contributing

Issues and pull requests are welcome. If you change the calculation engine, update the tests in `Formulas-test.tsx`, which act as the spec.

## 📄 License

Released under the [MIT License](LICENSE).

## ⚠️ Disclaimer

This calculator is for **informational purposes only** and is not financial advice. Rates, tax rules, and NHG limits change every year, so check the figures with a qualified mortgage advisor before you make decisions.
