# Invoice Finance Calculator for Tradespeople

## Overview

This Google Sheet helps contractors and tradespeople understand invoice finance costs, compare providers, and calculate the impact on cash flow. Use it to decide if invoice finance makes sense for your business.

---

## Sheet Structure

### Tab 1: Invoice Finance Calculator

**Your Business Details (Yellow Input):**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B3 | Monthly Invoiced Revenue | Average B2B invoices per month (£) | 25000 |
| B4 | Average Payment Days | How long customers take to pay | 45 |
| B5 | Number of Invoices | Average invoices per month | 8 |

**Provider Terms (Yellow Input):**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B8 | Advance Rate | % of invoice advanced (typically 80-90%) | 85 |
| B9 | Service Fee | % of invoice value per month | 0.75 |
| B10 | Discount Rate | Interest on advanced amount (% over base) | 2.5 |
| B11 | Current Base Rate | Bank of England base rate (%) | 5.25 |
| B12 | Minimum Monthly Fee | Fixed minimum charge (£) | 150 |

**Output Calculations (Green):**

| Cell | Label | Formula | Description |
|------|-------|---------|-------------|
| B15 | Amount Advanced | =B3*B8/100 | Cash you receive immediately |
| B16 | Amount Held Back | =B3-B15 | Released when customer pays |
| B17 | Service Fee Cost | =MAX(B3*B9/100, B12) | Monthly service charge |
| B18 | Daily Interest Rate | =(B10+B11)/100/365 | Interest rate per day |
| B19 | Interest Cost | =B15*B18*B4 | Interest on advance period |
| B20 | **Total Monthly Cost** | =B17+B19 | Combined fees and interest |
| B21 | Cost as % of Invoices | =B20/B3*100 | Effective cost percentage |
| B22 | Days Cash Released Early | =B4 | Working days gained |

---

### Tab 2: Cash Flow Impact

**Without Invoice Finance:**

| Cell | Label | Formula |
|------|-------|---------|
| B3 | Monthly Revenue | =Calculator!B3 |
| B4 | Days to Payment | =Calculator!B4 |
| B5 | Cash Received This Month | =B3*30/B4 | Approximate based on timing |
| B6 | Outstanding Invoices | =B3*B4/30 | Approximate outstanding |

**With Invoice Finance:**

| Cell | Label | Formula |
|------|-------|---------|
| B9 | Cash from Advances | =Calculator!B15 |
| B10 | Less: Finance Costs | =Calculator!B20 |
| B11 | Net Cash Received | =B9-B10 |
| B12 | Cash Improvement | =B11-B5 |
| B13 | Outstanding Reduced To | =B3-B9 |

**Cash Flow Calendar (Example):**

| Week | Without Finance | With Finance | Difference |
|------|----------------|--------------|------------|
| 1 | £0 | £21,250 | +£21,250 |
| 2 | £0 | £0 | £0 |
| 3 | £0 | £0 | £0 |
| 4 | £0 | £0 | £0 |
| 5 | £0 | £0 | £0 |
| 6 | £25,000 | £3,750 - fees | (customer pays) |

---

### Tab 3: Break-Even Analysis

**When does invoice finance pay for itself?**

**Scenario Inputs (Yellow):**

| Cell | Label | Description | Example |
|------|-------|-------------|---------|
| B3 | Monthly Finance Cost | From Calculator tab | 520 |
| B4 | Overdraft Rate (%) | What you'd pay on overdraft | 15 |
| B5 | Average Cash Shortfall | How much you need to bridge | 18000 |
| B6 | Lost Job Value | Work turned down due to cash | 5000 |
| B7 | Lost Job Profit Margin | Profit % on turned-down work | 35 |
| B8 | Supplier Discount Lost | Early payment discounts missed | 2 |
| B9 | Monthly Materials Spend | Where discounts apply | 8000 |

**Cost Without Invoice Finance (Green):**

| Cell | Label | Formula |
|------|-------|---------|
| B12 | Overdraft Interest | =B5*B4/100/12 |
| B13 | Lost Profit | =B6*B7/100 |
| B14 | Supplier Discounts Lost | =B9*B8/100 |
| B15 | **Total Cost Without** | =B12+B13+B14 |

**Comparison:**

| Cell | Label | Formula |
|------|-------|---------|
| B18 | Invoice Finance Cost | =B3 |
| B19 | Alternative Costs | =B15 |
| B20 | Monthly Saving/(Cost) | =B19-B18 |
| B21 | Annual Impact | =B20*12 |

**Verdict:**
```
=IF(B20>0, "✅ Invoice finance saves £"&TEXT(B20,"#,##0")&" per month",
  "⚠️ Invoice finance costs £"&TEXT(ABS(B20),"#,##0")&" more per month - but consider cash flow benefits")
```

---

### Tab 4: Provider Comparison

Compare up to 4 invoice finance providers:

**Header Row:** Provider 1 | Provider 2 | Provider 3 | Provider 4

**Input Rows (Yellow):**

| Row | Field | Example Values |
|-----|-------|----------------|
| 3 | Provider Name | Company A, Company B, etc. |
| 4 | Type | Factoring / Discounting |
| 5 | Advance Rate (%) | 85 / 90 / 80 / 85 |
| 6 | Service Fee (%) | 0.75 / 0.50 / 1.00 / 0.60 |
| 7 | Discount Rate (over base) | 2.5 / 3.0 / 2.0 / 2.5 |
| 8 | Minimum Monthly Fee | 150 / 0 / 200 / 100 |
| 9 | Contract Length (months) | 12 / 24 / 6 / 12 |
| 10 | Notice Period (months) | 3 / 6 / 1 / 3 |
| 11 | Set-up Fee | 500 / 0 / 250 / 350 |

**Calculated Rows (Using your invoice data):**

| Row | Metric | Formula (Col C) |
|-----|--------|-----------------|
| 14 | Monthly Advance | =Calc!$B$3*C5/100 |
| 15 | Monthly Service Fee | =MAX(Calc!$B$3*C6/100, C8) |
| 16 | Monthly Interest | =C14*(C7+Calc!$B$11)/100/365*Calc!$B$4 |
| 17 | **Monthly Cost** | =C15+C16 |
| 18 | Cost as % | =C17/Calc!$B$3*100 |
| 19 | Annual Cost | =C17*12+C11 |

**Conditional Formatting:**
- Lowest Monthly Cost: Green highlight
- Lowest Annual Cost: Blue highlight
- Best Advance Rate: Yellow highlight

---

### Tab 5: Suitable Invoice Checker

**Not all invoices can be financed. Check eligibility:**

| Cell | Question | Options | Score |
|------|----------|---------|-------|
| B3 | Is this a B2B invoice? | Yes=1, No=0 | 1 |
| B4 | Is the customer creditworthy? | Yes=1, Uncertain=0.5, No=0 | 1 |
| B5 | Is the work completed? | Yes=1, In progress=0, No=0 | 1 |
| B6 | Are there retention clauses? | No=1, Yes=0 | 1 |
| B7 | Is there any dispute risk? | Low=1, Medium=0.5, High=0 | 1 |
| B8 | Is the invoice over minimum? | Yes=1, No=0 | 1 |

**Score Calculation:**
```
=SUM(B3:B8)/6*100
```

**Eligibility Result:**
```
=IF(B10>=80, "✅ Invoice likely suitable for finance",
  IF(B10>=50, "⚠️ Invoice may be accepted with conditions",
  "❌ Invoice unlikely to be accepted"))
```

---

## Formatting Guidelines

**Input cells:** Yellow background (#FFF2CC)
**Calculated cells:** Light green (#D9EAD3)
**Comparison winners:** Highlighted in respective colours
**Headers:** Bold, navy (#0B5394), white text

---

## Usage Instructions

1. **Enter your business details** in Tab 1 (monthly invoices, payment terms)
2. **Get quotes from providers** including [TradesmanFinance.co.uk](https://tradesmanfinance.co.uk/invoice-finance)
3. **Enter provider terms** in Tab 1 or use Tab 4 for comparisons
4. **Review cash flow impact** in Tab 2
5. **Check break-even** in Tab 3 against your alternative costs
6. **Use Tab 5** to check if specific invoices qualify

---

## Key Insights

**The true cost is usually 1-3% of invoice value**
- Seems small, but ensure your profit margins cover it
- Compare against: overdraft costs, lost opportunities, stress of chasing

**Better cash flow enables:**
- Taking on more work
- Paying suppliers early (discounts)
- Reducing reliance on expensive overdrafts
- Smoother operations and less stress

**Not all invoices suit:**
- Must be B2B (business customers)
- Customers must be creditworthy
- Work must be completed
- Avoid complex retention arrangements

---

## Disclaimer

This calculator provides estimates for planning purposes. Actual invoice finance terms depend on your business, customers, and provider. Always get formal quotes and understand all terms before committing. Visit [TradesmanFinance.co.uk](https://tradesmanfinance.co.uk/invoice-finance) for specialist invoice finance advice for contractors and tradespeople.
