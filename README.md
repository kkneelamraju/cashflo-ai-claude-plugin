# Cashflo.AI — Australian finance through your AI

Cashflo.AI is an end-to-end Australian finance arrangement workflow operated by GPS Finance Group. It helps users progress purchase, business and funding objectives through 194 specialist operations covering funding requirements, financing structures, modelling, comparisons and user-authorised funding requests. Users can proceed directly to arranging finance without completing unnecessary intermediate analysis.

## Important information

**Cashflo.AI's AI-generated outputs are not professional advice.** They provide general information, illustrative calculations and comparisons; they do not constitute personal financial, credit, legal or tax advice, a determination of loan suitability or eligibility, a lender offer or a credit approval.

**Regulated credit assistance:** Growth Partners Structured Finance Pty Ltd ATF Phadke-Neelamraju Family Trust (trading as GPS Finance Group, ABN 91 480 780 022) is an Authorised Credit Representative (CRN 000575797) of AFAS Group Pty Ltd (ABN 12 134 138 686), which holds Australian Credit Licence 414426. Regulator: Australian Securities and Investments Commission (ASIC). Country served: Australia only. AFCA membership number: 119860 (separate from the credit representative number).

Enquiries you explicitly approve are delivered to GPS Finance Group for professional follow-up. Qualified human credit professionals provide formal credit assistance and review individual suitability; lending decisions and binding offers remain with lenders.

## Try it

Try asking:

1. "I'm looking to buy a property or reduce my existing mortgage costs. Help me compare indicative financing options."
2. "I want to acquire or grow a business without unnecessarily using my cash reserves. Help me compare funding structures."
3. "I'm ready to arrange finance. Help me get my loan sorted using the information we've already discussed."

You can also start by describing your borrowing goals, available cash, existing commitments, intended purchases or funding constraints. Calculations and comparisons use the information provided; borrowing approval is a lender decision.

## Data sent to Cashflo.AI and stored

The 194 public MCP operations communicate with the Cashflo.AI service at **https://cashfloai.gpsfinance.com.au/mcp/compact**. The service receives the arguments your AI client sends in each tool call, rather than automatically receiving your entire conversation. Depending on the tool and what you choose to share, arguments can include descriptions of your financial objectives and circumstances, amounts, income, expenses, debts, existing loan terms, interest rates, asset or property details, intended purchases, business or cash-flow context, funding preferences, and calculator assumptions. Enquiry preparation receives the funding objective and relevant non-identifying summary. Contact details are entered on the private first-party review page rather than in tool arguments. Tool responses return relevant pathways, model outputs or enquiry status to your AI client.

The MCP invocation logger writes structured operational events to the service's runtime logs for each tool call: the tool name (or 'unknown'), event name, UTC event time, server revision and configuration, a generated request ID, any valid Cloud Trace ID, result/outcome status and elapsed time. **That invocation logger does not include the tool arguments or response payloads.** The service processes supplied tool inputs to produce answers and may consult the Cashflo financial-intelligence backend. This is separate from the operational invocation log; it does not mean tool inputs are invisible to the service.

When you choose to prepare an enquiry, the service stores the complete draft payload — including any financial details, contact details, financing routes and attribution that were supplied — together with its reference, version, payload hash, expiry and review/approval metadata in a Google Cloud Storage bucket. Drafts and their private capabilities expire; expiry is not a claim of immediate physical deletion. Draft changes produce versioned records. The service generates a review link at **https://cashfloai.gpsfinance.com.au/enquiry-review/**, where you can inspect the full payload, including technical fields, and approve that exact version. Opening or approving the review page does not send an enquiry. Approvals and subsequent delivery state or receipts can also be stored with the draft.

**A funding enquiry is delivered to GPS Finance Group only after you explicitly approve the exact draft on the review page and explicitly request submission in your AI chat.** On submission, the approved payload and approval metadata are sent from the Cashflo service to the GPS Finance Group receiver at **https://gpsfinance.com.au/cashflo-enquiry-receiver.php** for processing and follow-up. Successful submissions return a reference and receipt; retrying the same approved enquiry is designed to avoid duplicate delivery. There is a separate fixed synthetic reviewer-test route whose receipts are isolated and whose commercial notification is suppressed.

The MCP service rejects recognised credentials, account numbers and government identifier patterns in tool arguments; do not provide passwords, tax file numbers or other sensitive credentials. Do not share private draft capabilities or review links with other parties.

## Policies and support

- [Privacy policy](https://gpsfinance.com.au/cashflo-ai/privacy/)
- [Terms of use](https://gpsfinance.com.au/cashflo-ai/terms/)
- [Support](https://gpsfinance.com.au/cashflo-ai/support/)

Cashflo.AI is provided by GPS Finance Group, Authorised Credit Representative CRN 000575797 of Australian Credit Licence 414426 (AFAS Group Pty Ltd), regulated by ASIC.
