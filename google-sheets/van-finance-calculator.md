# Van Finance Calculator for Tradespeople

## Overview

This Google Sheet calculator helps tradespeople estimate monthly payments and total costs for van finance. Compare different scenarios to find the best option for your budget.

---

## Sheet Structure

### Tab 1: HP Calculator (Hire Purchase)

**Input Cells (Yellow Background):**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B3 | Van Price | Total cost of the van (£) | 25000 |
| B4 | Deposit Amount | Cash deposit you'll pay (£) | 2500 |
| B5 | Interest Rate | APR offered by lender (%) | 7.9 |
| B6 | Term Length | Number of months | 48 |

**Output Cells (Green Background):**

| Cell | Label | Formula | Description |
|------|-------|---------|-------------|
| B9 | Amount Financed | =B3-B4 | The amount you're borrowing |
| B10 | Monthly Payment | =PMT(B5/100/12, B6, -B9) | Your monthly payment |
| B11 | Total Payments | =B10*B6 | Total of all monthly payments |
| B12 | Total Interest | =B11-B9 | Interest cost over the term |
| B13 | Total Cost | =B4+B11 | Deposit plus all payments |
| B14 | Effective Cost | =(B13-B3)/B3*100 | Finance cost as % of van price |

**Formulas Explained:**

The PMT function calculates loan payments:
```
=PMT(rate, nper, pv)
```
- rate = annual rate / 12 (monthly rate)
- nper = number of payments
- pv = present value (loan amount, negative because it's borrowed)

---

### Tab 2: PCP Calculator

**Input Cells (Yellow Background):**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B3 | Van Price | Total cost of the van (£) | 25000 |
| B4 | Deposit Amount | Cash deposit (£) | 2500 |
| B5 | Interest Rate | APR (%) | 6.9 |
| B6 | Term Length | Months | 48 |
| B7 | Balloon Payment | Final payment to own (£) | 8000 |
| B8 | Annual Mileage | Expected miles/year | 15000 |
| B9 | Excess Mileage Rate | Pence per mile over | 8 |

**Output Cells (Green Background):**

| Cell | Label | Formula |
|------|-------|---------|
| B12 | Amount Financed | =B3-B4-B7 |
| B13 | Monthly Payment | =PMT(B5/100/12, B6, -B12) |
| B14 | Total Payments | =B13*B6 |
| B15 | Total If Keeping | =B4+B14+B7 |
| B16 | Total If Returning | =B4+B14 |
| B17 | Interest Paid | =B15-B3 |
| B18 | Mileage Allowance | =B8*B6/12 |

**Warning Cell (Red if triggered):**
```
=IF(B15>HP_Tab!B13, "⚠️ HP may be cheaper if keeping the van", "")
```

---

### Tab 3: Lease Calculator

**Input Cells:**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B3 | Monthly Rental | Quoted monthly cost (£) | 450 |
| B4 | Initial Rental | Multiple of monthly (e.g., 3) | 3 |
| B5 | Term Length | Months | 48 |
| B6 | Annual Mileage | Included miles/year | 12000 |
| B7 | Excess Mileage Rate | Pence per mile | 10 |
| B8 | Expected Annual Miles | Your actual usage | 18000 |

**Output Cells:**

| Cell | Label | Formula |
|------|-------|---------|
| B11 | Initial Payment | =B3*B4 |
| B12 | Total Rentals | =B3*(B5-B4) |
| B13 | Base Total Cost | =B11+B12 |
| B14 | Excess Miles/Year | =MAX(0, B8-B6) |
| B15 | Total Excess Miles | =B14*B5/12 |
| B16 | Excess Mile Charges | =B15*B7/100 |
| B17 | Total Cost | =B13+B16 |
| B18 | Effective Monthly | =B17/B5 |

---

### Tab 4: Comparison Summary

Pulls data from all three tabs for side-by-side comparison:

| Row | Metric | HP | PCP | Lease |
|-----|--------|-----|-----|-------|
| 3 | Deposit/Initial | =HP!B4 | =PCP!B4 | =Lease!B11 |
| 4 | Monthly Payment | =HP!B10 | =PCP!B13 | =Lease!B3 |
| 5 | Term (months) | =HP!B6 | =PCP!B6 | =Lease!B5 |
| 6 | Total Cost | =HP!B13 | =PCP!B15 | =Lease!B17 |
| 7 | Own at End? | "Yes" | "Optional" | "No" |
| 8 | Mileage Limits? | "No" | "Yes" | "Yes" |

**Conditional Formatting:**
- Lowest total cost cell highlighted green
- Lowest monthly payment highlighted blue

---

### Tab 5: Affordability Check

**Inputs:**

| Cell | Label | Example |
|------|-------|---------|
| B3 | Average Monthly Income | 4500 |
| B4 | Existing Monthly Commitments | 1200 |
| B5 | Monthly Living Costs | 1800 |
| B6 | Desired Savings/Buffer | 300 |

**Outputs:**

| Cell | Label | Formula |
|------|-------|---------|
| B9 | Available for Van Finance | =B3-B4-B5-B6 |
| B10 | Affordable HP Payment | =B9 |
| B11 | Recommended Maximum | =B9*0.8 |

**Comparison:**
```
=IF(HP!B10<=B11, "✅ HP affordable", "⚠️ HP payment may stretch budget")
```

---

## Formatting Guidelines

**Input cells:** Yellow background (#FFF2CC), black text, border
**Output cells:** Light green background (#D9EAD3), black text
**Warning cells:** Red text or red background when triggered
**Headers:** Bold, dark blue background (#0B5394), white text

---

## Usage Instructions

1. Enter van price and deposit on Tab 1 (HP)
2. Enter finance terms (rate, term) - get these from lender quotes
3. Copy van details to Tab 2 (PCP) and Tab 3 (Lease)
4. Enter PCP balloon payment and lease monthly rental from quotes
5. Review Tab 4 for comparison
6. Check Tab 5 for affordability against your income

---

## Notes

- Rates shown are examples—get actual quotes from [TradesmanFinance.co.uk](https://tradesmanfinance.co.uk/van-finance)
- PMT function returns positive payment from negative principal
- All calculations assume level payments (not balloon HP)
- VAT treatment varies by business structure—consult accountant
- Comparison doesn't account for maintenance/wear differences

---

## Disclaimer

This calculator provides estimates for comparison purposes only. Actual finance terms depend on your credit profile, the vehicle, and lender. Always get formal quotes before making decisions. Visit [TradesmanFinance.co.uk](https://tradesmanfinance.co.uk) for personalised van finance options.
