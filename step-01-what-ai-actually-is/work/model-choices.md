# Model choices

Date: 23 December 2026

## My app today

- **Models:** DeepSeek V4.1 Flash, GLM 4.5, Kimi K3.1 Pro, Qwen 3.8 Flash, Nemotron 3.5 Super VL
- **Effort settings:** Low, Medium, High, Max
- **Currently selected:** DeepSeek V4.1 Flash — Free — Low effort

## My choices for the five Copperleaf jobs

| Job | Model | Effort | Why (my reason) |
| --- | --- | --- | --- |
| Matching payments | Kimi K3.1 Pro | Medium | matching payments requires careful checking of invoice numbers, payment references, and amounts. I want a good balance between accuracy and efficiency without using maximum effort unnecessarily. |
| The month-end report | DeepSeek V4.1 Flash | High | the month-end report requires checking figures, comparing totals, and identifying inconsistencies. High effort should help with careful analysis and reduce the chance of mistakes. |
| Drafting a reminder | DeepSeek V4.1 Flash | Low | drafting a payment reminder is a straightforward writing task. It doesn't require complex analysis, so Low effort should be sufficient to produce a clear and professional message efficiently. |
| Summarising a customer email | DeepSeek V4.1 Flash | Medium | summarising a customer email requires understanding the main points, identifying important details, and avoiding missing key information. Medium effort provides a good balance between accuracy and efficiency. |
| A decision note for Amira | DeepSeek V4.1 Flash | High | a decision note for Amira requires careful evaluation of the available information, policy requirements, risks, and possible consequences. High effort should help produce a well-reasoned and reliable recommendation. |

## Tested

| Job | Setting | Time | Right? | Sections right? | What it left out or added |
| --- | --- | --- | --- | --- | --- |
| Job A — invoice counting | DeepSeek V4.1 Flash, Low effort | 7 seconds | Yes — 5 open invoices, total $10,211.79; matches the independently checked Step 00 total | N/A — invoice counting, no policy sections | Nothing recorded |
| Job A — invoice counting | Nemotron 3.5 Super VL, effort not recorded | 16 seconds | Yes — 5 open invoices, total $10,211.79; matches the independently checked Step 00 total | N/A — invoice counting, no policy sections | Nothing recorded |
| Job B — policy judgment | DeepSeek V4.1 Flash, Low effort, first run | 18 seconds | Yes — quotations checked against the original policy and confirmed correct | Partly — Section 4.1 quotation was less complete than the third run's | Section 4.1 quotation was less complete than the third run's; nothing recorded as added |
| Job B — policy judgment | Nemotron 3.5 Super VL, effort not recorded, second run | 18 seconds | Yes — quotations checked against the original policy and confirmed correct | Partly — Section 4.1 quotation was less complete than the third run's | Section 4.1 quotation was less complete than the third run's; nothing recorded as added |
| Job B — policy judgment | DeepSeek V4.1 Flash, Low effort, third run | 17 seconds | Yes — quotations checked against the original policy and confirmed correct | Yes — included both Section 4.1 hold conditions, and quotations were confirmed correct | Nothing recorded |

- **Which jobs is the cheaper setting good enough for?** invoice counting
- **Which jobs need the stronger model?** Calculation
- **What would always picking the strongest model cost Copperleaf?** Copperleaf would waste money and usage limits, and simple tasks would take more time than necessary
