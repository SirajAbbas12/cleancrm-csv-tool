# CleanCRM - Changelog

P1 (9d33431): CSV cleaning clean-v2
P2 (3561d9f): Phone validation + mismatch
P3 (7176364): Date detection + safe ISO dropdown
P4 (NEW): Detailed error report preview + CSV download with customer info
P5 final: Native Excel date values with yyyy-mm-dd format verified. Both sheets preserved. Sheet_Name column in error report.

## P2 Fix + Filter Feature (041ce2d)
- India (+91) added to COUNTRY_CODE_MAP (was missing)
- Issue Report category filter added (Invalid Phones, Mismatch, Invalid Dates, Ambiguous, Invalid Emails, Missing, Duplicates)
- 50-contact regression test: P2 PASS (5 invalid phones, 5 mismatch), P3 PASS (5 invalid dates, 10 ambiguous/non-ISO)

## P2 Fix R0046 (isValidPhone regex)
- Regex changed to allow single "+" at start only
- "++919876543210" now flagged as Invalid phone (not country mismatch)
- 60-contact test: 6 invalid phones, 6 mismatches - PASS
