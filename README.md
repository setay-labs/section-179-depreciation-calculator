# Section 179 Depreciation & Buy vs. Lease Calculator

Single-file, zero-external-dependency web utility for Setay Labs (`https://setaylabs.org/section-179-depreciation-calculator/`).

## Features
- **2025 & 2026 IRS Section 179 Caps**: Includes standard equipment caps, phase-out thresholds, and heavy SUV (>6,000 lb GVWR) caps.
- **Stacked First-Year Write-Off**: Calculates Section 179 deduction, optional bonus depreciation, and first-year 20% MACRS depreciation.
- **Buy vs. Lease Comparison**: Computes after-tax net effective purchase cost (factoring residual resale value) against after-tax total lease cost.
- **Shareable URL State & Spec Sheet**: Full `URLSearchParams` serialization and one-click clipboard copy for links and plain-text spec sheets.

## Local Verification
```powershell
node "<path-to-audit_utility.mjs>" . --require-calc-engine
node --test .agents/tests/calc.test.mjs
node --test .agents/tests/content.test.mjs
```
