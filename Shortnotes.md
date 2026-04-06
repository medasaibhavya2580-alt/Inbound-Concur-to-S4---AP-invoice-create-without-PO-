 Credit/Debit Memo Posting:
 
1. For Non‑PO Credit/Debit Memos

Use BAPI_ACC_DOCUMENT_POST
Suitable for pure FI postings (Vendor/Customer adjustments)
Updates BKPF (Header) and BSEG (Line Items)
Does NOT update MM tables like RBKP/RSEG
Used when there is no PO reference

2. For PO-Based Credit/Debit Memos

Use Standard API: API_SUPPLIERINVOICE_PROCESS
Equivalent to MIRO posting
Supports:
PO Invoice
PO Credit Memo
Subsequent Debit/Credit
Updates RBKP/RSEG + corresponding FI documents
Handles GR/IR, PO history, invoice checks
Recommended by SAP for all PO-related postings
