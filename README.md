# Cashflo.AI — Australian finance through your AI

Cashflo.AI is an end-to-end Australian finance arrangement workflow operated by GPS Finance Group. It helps users progress purchase, business and funding objectives through ten public finance workflows powered by 194 specialist operations covering funding requirements, financing structures, modelling, comparisons and user-authorised funding requests. Users can proceed directly to arranging finance without completing unnecessary intermediate analysis.

## Important information

Cashflo.AI provides general information, indicative calculations and comparisons only. Cashflo.AI's AI-generated outputs are not professional advice. It is not personal financial, credit, legal or tax advice, and it is not a lender; lending decisions remain with lenders. Enquiries you approve go to GPS Finance Group (Growth Partners Structured Finance Pty Ltd ATF Phadke-Neelamraju Family Trust, ABN 91 480 780 022), Authorised Credit Representative CRN 000575797 of Australian Credit Licence 414426 held by AFAS Group Pty Ltd (ABN 12 134 138 686), regulated by the Australian Securities and Investments Commission (ASIC). Serves Australia only. Formal regulated credit assistance is provided by qualified human credit professionals at GPS Finance Group.

## Try it

Try asking:

1. "I'm looking to buy a property or reduce my existing mortgage costs. Help me work out my best financing options."
2. "I want to acquire or grow a business without unnecessarily using my cash reserves. Help me structure the funding."
3. "I'm ready to arrange finance. Help me get my loan sorted using the information we've already discussed."

You can also start by describing your borrowing goals, available cash, existing commitments, intended purchases or funding constraints. Calculations and comparisons use the information provided; borrowing approval is a lender decision.

## Data sent to Cashflo.AI and stored

The ten public MCP tools communicate with the Cashflo.AI service at **https://cashfloai.gpsfinance.com.au/mcp**. The service receives the arguments your AI client sends in each tool call, rather than automatically receiving your entire conversation. Depending on the tool and what you choose to share, arguments can include descriptions of your financial objectives and circumstances, amounts, income, expenses, debts, existing loan terms, interest rates, asset or property details, intended purchases, business or cash-flow context, funding preferences, and calculator assumptions. Enquiry preparation receives the funding objective and relevant non-identifying summary. Contact details are entered on the private first-party review page rather than in tool arguments. Tool responses return relevant pathways, model outputs or enquiry status to your AI client.

The MCP invocation logger writes structured operational events to the service's runtime logs for each tool call: the tool name (or 'unknown'), event name, UTC event time, server revision and configuration, a generated request ID, any valid Cloud Trace ID, result/outcome status and elapsed time. **That invocation logger does not include the tool arguments or response payloads.** The service processes supplied tool inputs to produce answers and may consult the Cashflo financial-intelligence backend. This is separate from the operational invocation log; it does not mean tool inputs are invisible to the service.

When client signals are available, operational analytics also record bounded assistant/platform, attribution signal, transport profile, origin tool and release labels. Unrecognised or conflicting signals remain unknown. Attribution associated with an enquiry is retained with the draft through revisions, saved progress and the verified receipt, supporting enquiry-source reporting.

When you choose to prepare an enquiry, the service stores its draft payload, including the supplied financing details, contact details, attribution, reference, version, expiry, and review and delivery metadata. The tool returns a private first-party review link where you can enter contact details, review your finance request and send it. Progress is saved for 24 hours. Opening the page or saving progress does not send an enquiry. Draft and link expiry do not mean immediate physical deletion.

**A funding enquiry is delivered to GPS Finance Group only after your explicit authorisation.** Review the current details and click **Get My Finance Sorted** on the private page to send the enquiry directly. No return to chat or additional submission is needed. The existing explicit MCP submission remains available only for an already approved, unsent draft. On submission, the approved payload and approval metadata are sent from the Cashflo service to the GPS Finance Group receiver at **https://gpsfinance.com.au/cashflo-enquiry-receiver.php** for processing and follow-up. Successful submissions return a reference and receipt; retrying the same approved enquiry is designed to avoid duplicate delivery. There is a separate fixed synthetic reviewer-test route whose receipts are isolated and whose commercial notification is suppressed.

The MCP service rejects recognised credentials, account numbers and government identifier patterns in tool arguments; do not provide passwords, tax file numbers or other sensitive credentials. Do not share private draft capabilities or review links with other parties.

## Policies and support

- [Privacy policy](https://gpsfinance.com.au/cashflo-ai/privacy/)
- [Terms of use](https://gpsfinance.com.au/cashflo-ai/terms/)
- [Support](https://gpsfinance.com.au/cashflo-ai/support/)

Cashflo.AI is provided by GPS Finance Group, Authorised Credit Representative CRN 000575797 of Australian Credit Licence 414426 (AFAS Group Pty Ltd), regulated by ASIC.
