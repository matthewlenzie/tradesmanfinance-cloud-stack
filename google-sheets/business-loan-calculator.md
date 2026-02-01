# Business Loan Calculator for Tradespeople

## Overview

This Google Sheet helps tradespeople calculate business loan costs, compare offers, and assess affordability before borrowing. Use it to make informed decisions about business finance.

---

## Sheet Structure

### Tab 1: Loan Calculator

**Input Cells (Yellow Background):**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B3 | Loan Amount | How much you want to borrow (£) | 15000 |
| B4 | Interest Rate | APR quoted by lender (%) | 9.5 |
| B5 | Term (Months) | Repayment period | 36 |
| B6 | Arrangement Fee | One-off fee charged (£) | 250 |
| B7 | Monthly Fee | Any ongoing monthly charges (£) | 0 |

**Output Cells (Green Background):**

| Cell | Label | Formula | Description |
|------|-------|---------|-------------|
| B10 | Monthly Payment | =PMT(B4/100/12, B5, -B3) | Core monthly repayment |
| B11 | Total Monthly Cost | =B10+B7 | Including any monthly fees |
| B12 | Total Repayments | =B10*B5 | Sum of all monthly payments |
| B13 | Total Interest | =B12-B3 | Interest charged over term |
| B14 | Total Fees | =B6+(B7*B5) | All fees combined |
| B15 | Total Cost of Loan | =B12+B14 | Everything you'll pay |
| B16 | True Cost | =B15-B3 | Total cost minus amount borrowed |
| B17 | Effective APR | =RATE(B5,-B11,B3-B6)*12*100 | APR including all costs |

**Formula Note:**
The Effective APR calculation uses RATE function to find the true interest rate when fees are included:
```
=RATE(periods, payment, present_value) * 12 * 100
```

---

### Tab 2: Comparison Calculator

Compare up to 4 loan offers side by side:

**Headers Row 2:** Offer 1 | Offer 2 | Offer 3 | Offer 4

**Input Rows (Yellow):**

| Row | Field | Col C | Col D | Col E | Col F |
|-----|-------|-------|-------|-------|-------|
| 3 | Lender Name | (text) | (text) | (text) | (text) |
| 4 | Loan Amount | 15000 | 15000 | 15000 | 15000 |
| 5 | Interest Rate (%) | 9.5 | 8.9 | 11.0 | 7.5 |
| 6 | Term (months) | 36 | 48 | 24 | 36 |
| 7 | Arrangement Fee | 250 | 0 | 150 | 500 |
| 8 | Monthly Fee | 0 | 10 | 0 | 0 |

**Calculated Rows (Green):**

| Row | Field | Formula (Col C example) |
|-----|-------|------------------------|
| 11 | Monthly Payment | =PMT(C5/100/12, C6, -C4) |
| 12 | Total Monthly | =C11+C8 |
| 13 | Total Repaid | =C11*C6 |
| 14 | Total Interest | =C13-C4 |
| 15 | Total Fees | =C7+(C8*C6) |
| 16 | **Total Cost** | =C13+C15 |
| 17 | Effective APR | =RATE(C6,-C12,C4-C7)*12*100 |

**Conditional Formatting:**
- Row 16 (Total Cost): Highlight minimum value in green
- Row 12 (Monthly Payment): Highlight minimum in blue
- Row 17 (Effective APR): Highlight minimum in yellow

**Best Value Indicator:**
```
=CONCATENATE("Best overall value: ", INDEX(C3:F3, MATCH(MIN(C16:F16), C16:F16, 0)))
```

---

### Tab 3: Affordability Assessment

**Income Section (Yellow):**

| Cell | Label | Example |
|------|-------|---------|
| B3 | Average Monthly Revenue | 6000 |
| B4 | Seasonal Variation (low month) | 3500 |
| B5 | Average Monthly Profit | 2800 |
| B6 | Profit in Slow Month | 1500 |

**Existing Commitments (Yellow):**

| Cell | Label | Example |
|------|-------|---------|
| B9 | Van Finance | 350 |
| B10 | Equipment Finance | 120 |
| B11 | Other Loans | 0 |
| B12 | Business Subscriptions | 80 |
| B13 | Personal Drawings Needed | 2000 |

**Calculations (Green):**

| Cell | Label | Formula |
|------|-------|---------|
| B16 | Total Commitments | =SUM(B9:B13) |
| B17 | Available (Average) | =B5-B16 |
| B18 | Available (Slow Month) | =B6-B16 |
| B19 | Safe Loan Budget | =MIN(B17, B18)*0.7 |

**Recommendation:**
```
=IF(Calc!B11<=B19, "✅ Loan payment is affordable", 
  IF(Calc!B11<=B17, "⚠️ May struggle in slow months",
  "❌ Loan payment exceeds comfortable budget"))
```

---

### Tab 4: ROI Calculator

**Use this when borrowing for a specific business purpose:**

**Investment Details (Yellow):**

| Cell | Label | Example |
|------|-------|---------|
| B3 | Purpose of Loan | "New equipment" |
| B4 | Loan Amount | 10000 |
| B5 | Expected Monthly Revenue Increase | 800 |
| B6 | Expected Monthly Cost Savings | 200 |
| B7 | Loan Term (months) | 36 |
| B8 | Monthly Loan Payment | 320 |

**ROI Calculations (Green):**

| Cell | Label | Formula |
|------|-------|---------|
| B11 | Monthly Benefit | =B5+B6 |
| B12 | Net Monthly Gain | =B11-B8 |
| B13 | Total Benefit Over Term | =B11*B7 |
| B14 | Total Loan Cost | =B8*B7 |
| B15 | Net Gain Over Term | =B13-B14 |
| B16 | ROI Percentage | =B15/B4*100 |
| B17 | Payback Period (months) | =B4/B11 |

**Viability Check:**
```
=IF(B12>0, "✅ Investment generates positive cash flow",
  IF(B15>0, "⚠️ Profitable overall but cash flow negative monthly",
  "❌ Investment may not cover loan costs"))
```

---

### Tab 5: Early Repayment Calculator

**For assessing early settlement options:**

**Current Loan Status:**

| Cell | Label | Example |
|------|-------|---------|
| B3 | Original Loan Amount | 15000 |
| B4 | Monthly Payment | 482 |
| B5 | Total Term (months) | 36 |
| B6 | Payments Made So Far | 12 |
| B7 | Early Settlement Fee (%) | 2 |

**Calculations:**

| Cell | Label | Formula |
|------|-------|---------|
| B10 | Payments Remaining | =B5-B6 |
| B11 | Amount Still Owed (approx) | =PV(0.08/12, B10, -B4) |
| B12 | Early Settlement Fee | =B11*B7/100 |
| B13 | Total to Settle | =B11+B12 |
| B14 | Remaining Scheduled Payments | =B4*B10 |
| B15 | Saving by Settling Early | =B14-B13 |

**Note:** Actual settlement figure must be confirmed with lender—this is an estimate.

---

## Formatting Guidelines

**Input cells:** Yellow background (#FFF2CC), black text, border
**Calculated cells:** Light green (#D9EAD3), black text
**Status/recommendation cells:** Green for good, orange for caution, red for warning
**Headers:** Bold, navy background (#0B5394), white text

---

## Usage Instructions

1. **Get quotes** from multiple lenders including [TradesmanFinance.co.uk](https://tradesmanfinance.co.uk/business-loans)
2. **Enter each quote** in Tab 2 for comparison
3. **Check affordability** in Tab 3 against your actual finances
4. **Calculate ROI** in Tab 4 if the loan is for a specific investment
5. **Review total costs**, not just monthly payments

---

## Important Notes

- Always compare Total Cost, not just monthly payments or interest rates
- Longer terms mean lower payments but higher total cost
- Fees can significantly impact effective APR
- Affordability should be based on your worst month, not your best
- Get formal quotes—this calculator provides estimates only

---

## Disclaimer

This calculator provides estimates for planning purposes. Actual loan terms depend on your credit profile, business circumstances, and lender assessment. Always get formal quotes and read terms carefully. Visit [TradesmanFinance.co.uk](https://tradesmanfinance.co.uk/business-loans) for tailored business loan options for tradespeople.
