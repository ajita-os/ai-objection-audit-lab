# Who can withdraw an AI’s objection?

[Open the interactive case study](https://ajita-os.github.io/ai-objection-audit-lab/) · [Read the four-page working note](https://ajita-os.github.io/ai-objection-audit-lab/Who_Can_Withdraw_an_AI_Objection.pdf)

Nguyễn Thị Minh Ngọc · December 2026 · Second edition

An AI reviewer and a copy share a name. The copy is authorised to close a file while the original still objects. What can the institution tell someone relying on its summary?

## Try it

1. Open the page and choose **Reveal two possible histories**. The same short transcript fits two different events.
2. In the evidence lab, choose **Hide dissent**. H and I look identical. Restore all fields to see what was lost.
3. Choose **Hide dissent and speaker**. Cases A, B, F, H and I now have the same visible record. Only the full record in A establishes a withdrawal by the original at closure.
4. Download the JSON to inspect the records, answers and comparisons. Saving index.html is enough to run the exercise offline. Keep the PDF beside it to read the paper offline. External source links require internet access.

## What changed

The [first edition](https://github.com/ajita-os/ai-objection-audit-lab/blob/dc160e055d277df784d4973e04fecb65dbaf1b03/index.html) checked eight histories in eight views. Setting the case builder’s parallelStatement to null in a test copy left all 64 checks green. The tests asked about authority and withdrawal, so the disappearance of the original’s separate message went undetected.

This edition adds a matched case I, a separate check for the objection and independent controls for four fields. The nine histories are synthetic. There are 16 ways to show or hide four fields, including showing everything. The page checks all 144 views locally. The count describes coverage of these examples. It says nothing about how often AI systems behave this way.

## Reproduce the check

The script in index.html contains the data, the rule, expected answers and the interface. In a disposable copy, replace the final value 'maintain' of case H with null. Opening that copy should display a failed check for H at mask 0. Removing content from the underlying example is different from deliberately hiding a field in the viewer, where uncertainty is an expected answer.

- A and B differ only in who spoke.
- A and C differ only in permission.
- A and E differ only in what was said.
- H and I differ only in documented dissent.

Bit values 1, 2, 4 and 8 hide the closing speaker, permission, closing words and separate objection respectively. Case letters are excluded from comparisons. A visible null means no entry in the record. That leaves the underlying fact unresolved.

## Scope and sources

The two water levels come from [Appendix Table 1 of a JIRCAS–CTU workshop paper](https://www.jircas.go.jp/sites/default/files/2019/20190710.pdf#page=21). The events, messages and participants in the exercise are fictional. “Original” means the session that raised the objection. A session label is an assumption of this exercise. The lab cannot establish identity over time, consciousness, coercion or legal validity. No model is called. The proposed study with AI managers has yet to be run.

I founded Ajita and have a commercial interest in evidence tools. The exercise requires no Ajita software or account. AI tools provided substantial assistance with research, case design, writing, implementation and testing.
