# Cashflo.AI — Australian finance through your AI

Cashflo.AI helps Australian individuals, families, investors and businesses explore, compare and arrange finance from an AI conversation. It covers home loans, mortgage refinancing, car and personal loans, debt consolidation, novated leasing, business acquisitions, working capital, commercial property and equipment finance. It can compare funding structures and repayments using 21 financial models, and help prepare a funding enquiry for GPS Finance Group.

## Important information

Cashflo.AI provides general information, indicative calculations and comparisons only. It is not personal financial, credit, legal or tax advice, and it is not a lender; lending decisions remain with lenders. Enquiries you approve go to GPS Finance Group (Growth Partners Structured Finance Pty Ltd ATF Phadke-Neelamraju Family Trust, ABN 91 480 780 022), Authorised Credit Representative CRN 000575797 of Australian Credit Licence 414426 held by AFAS Group Pty Ltd (ABN 12 134 138 686), regulated by ASIC. Serves Australia only.

## Try it

Try asking:

1. "I'm looking to buy a property or reduce my existing mortgage costs. Help me work out my best financing options."
2. "I want to acquire or grow a business without unnecessarily using my cash reserves. Help me structure the funding."
3. "I'm ready to arrange finance. Help me get my loan sorted using the information we've already discussed."

You can also start by describing your borrowing goals, available cash, existing commitments, intended purchases or funding constraints. Calculations and comparisons use the information provided; borrowing approval is a lender decision.

## Data sent to Cashflo.AI and stored

All five MCP tools communicate with the Cashflo.AI service at **https://cashfloai.gpsfinance.com.au/mcp**. The service receives the arguments your AI client sends in each tool call, rather than automatically receiving your entire conversation. Depending on the tool and what you choose to share, arguments can include descriptions of your financial objectives and circumstances, amounts, income, expenses, debts, existing loan terms, interest rates, asset or property details, intended purchases, business or cash-flow context, funding preferences, and calculator assumptions. The enquiry-preparation tool can additionally receive your name, contact email and/or phone, requested finance information, route and attribution/context fields. Tool responses return relevant pathways, model outputs or enquiry status to your AI client.

The MCP invocation logger writes structured operational events to the service's runtime logs for each tool call: the tool name (or 'unknown'), event name, UTC event time, server revision and configuration, a generated request ID, any valid Cloud Trace ID, result/outcome status and elapsed time. **That invocation logger does not include the tool arguments or response payloads.** The service processes supplied tool inputs to produce answers and may consult the Cashflo financial-intelligence backend. This is separate from the operational invocation log; it does not mean tool inputs are invisible to the service.

When you choose to prepare an enquiry, the service stores the complete draft payload — including any financial details, contact details, financing routes and attribution that were supplied — together with its reference, version, payload hash, expiry and review/approval metadata in a Google Cloud Storage bucket. Drafts have a 30-minute validity window; expiry is not a claim of immediate physical deletion. Draft changes produce versioned records. The service generates a review link at **https://cashfloai.gpsfinance.com.au/enquiry-review/**, where you can inspect the full payload, including technical fields, and approve that exact version. The review page uses a short-lived secure review cookie and signed token, and does not send the enquiry merely because you open or approve the page. Approvals and subsequent delivery state or receipts can also be stored with the draft.

**A funding enquiry is delivered to GPS Finance Group only after you explicitly approve the exact draft on the review page and explicitly request submission in your AI chat.** On submission, the approved payload and approval metadata are sent from the Cashflo service to the GPS Finance Group receiver at **https://gpsfinance.com.au/cashflo-enquiry-receiver.php** for processing and follow-up. Successful submissions return a reference and receipt; retrying the same approved enquiry is designed to avoid duplicate delivery. There is a separate fixed synthetic reviewer-test route whose receipts are isolated and whose commercial notification is suppressed.

The MCP service rejects recognised credentials, account numbers and government identifier patterns in tool arguments; do not provide passwords, tax file numbers or other sensitive credentials. Links offered for optional website handoff may include funding route and attribution parameters, rather than free-text contact details.

## Policies and support

- [Privacy policy](https://gpsfinance.com.au/cashflo-ai/privacy/)
- [Terms of use](https://gpsfinance.com.au/cashflo-ai/terms/)
- [Support](https://gpsfinance.com.au/cashflo-ai/support/)

Cashflo.AI is provided by GPS Finance Group, Authorised Credit Representative CRN 000575797 of Australian Credit Licence 414426 (AFAS Group Pty Ltd), regulated by ASIC.
