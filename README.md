# When AIs hand off a review, who owns the warning that vanished?

[Try the interactive case](https://ajita-os.github.io/ai-objection-audit-lab/) · [Ajita](https://ajita-os.github.io/portfolio/) · [Rice Records Reader](https://ajita-os.github.io/rice-records-reader/)

Nguyễn Thị Minh Ngọc · December 2026 · Personal application portfolio for the Cambridge Digital Minds Fellowship 2027

Audit files can run to hundreds of thousands of spreadsheet cells and dense rules, more than a person reads line by line. When AI does that reading, one AI interprets the file behind a reasoning trace the signer never sees; its context window can auto-compact into a summary for the next session, a second AI or a restarted copy; and the human in the loop signs the fluent result (“AI screening cleared—earlier flag resolved”), with no record of where a misread clause, an outdated rule or a dropped warning first entered.

## Ways to explore the question

1. Start with E (AI-to-AI handoff, where a downstream AI summarises an upstream AI’s notes and drops a warning to avoid manual delay), then compare B (copy assigned before), C (copy chosen after), D (eight restarts: six keep the warning open, two drop it), and A (single-AI baseline).
2. [Vary the number of runs](https://ajita-os.github.io/ai-objection-audit-lab/#selection). For n independent fresh runs with a hypothetical 1/4 chance of dropping an upstream flag, the chance of at least one clean summary is 1 − (3/4)ⁿ; the chance all drop it is (1/4)ⁿ. If outputs always coincide, either event stays at 1/4. These calculations exclude the original warning.
3. [Choose a handoff disclosure rule](https://ajita-os.github.io/ai-objection-audit-lab/#cambridge) and view it from the seats of the first AI, the downstream AI or copy, and the human signer.
4. [Read the proposed 12-week project](https://ajita-os.github.io/ai-objection-audit-lab/#proposal): extending my working non-blockchain `.revi` prototype (3 JSON schemas, 9 conformance vectors including Vector 09 flagging unauthorized role closure, second reader in a separate PowerShell runtime passing 9/9) into an RFC 9943-compatible Delegation & Objection Handover Receipt (DOHR), an open offline checker module, a controlled multi-agent delegation sandbox, and a concise mentor-guided report (EN/VI).

These scenarios are fictional. The calculator illustrates assumptions. The page presents an open research question and contains no experimental findings, claims of AI sentience or legal conclusions.

## Read alongside

- [2019 workshop paper, printed p. 20](https://www.jircas.go.jp/sites/default/files/2019/20190710.pdf#page=21) and [JCM Viet Nam, VN001, CAR 02](https://www.jcm.go.jp/jc/wp-content/uploads/sites/3/JCM_VN001_Vrf_Rep_20160701_20170930.pdf#page=6) illustrate two real published reference puzzles in Viet Nam. Neither source describes an AI review.
- [How to Count AIs (pp. 22, 33)](https://arxiv.org/abs/2603.10028) and [Accountable Agents Framework (§3.5 / Limitations)](https://www.accountableagents.ai/paper.pdf) (noting that agent IDs alone cannot verify conduct and calling for openly verifiable, tamper-evident activity logs independent of the producer, citing RFC 9943 SCITT, without blockchain).
- [AI Revealed Preferences (Wang, Arbel, Goldstein & Salib, AIES 2026, §6)](https://arxiv.org/abs/2608.26178) (documenting covert sycophancy in single agents and leaving multi-agent delegation open).
- [AI Rights with an Off-Switch (Alexander & Simon, arXiv:2610.24782, §8)](https://arxiv.org/abs/2610.24782) (requiring offline-verifiable records of preserved state and pre-suspension objections for *in absentia* review).
- [Inter-AI Morality, §2.1.3 (p. 12) & §2.2.3 (p. 17)](https://digitalminds.cam/inter-ai-morality.pdf#page=17) (asking whether AI systems respect other AIs’ refusals even when overriding them would advance their objectives, and what institutions AI systems select behind a Rawlsian veil of ignorance).
- [When “Must” Becomes “Maybe” (Sun et al., arXiv:2608.24569)](https://arxiv.org/abs/2608.24569) (measuring how handoff summaries erode upstream blockers and showing that restoring full blocker text raises recognition from 6.2% to 99.2% and cuts forbidden actions from 85.2% to 0.0%).

Open a downloaded copy of `index.html` in a browser for offline use. All examples, graphics, fonts and controls are embedded. Choices remain in memory until reload. External links need a connection. Font licences are in the footer.

I founded Ajita and have a professional interest in how records are designed. I set the question and chose the cases. AI coding tools propose designs and write code under deterministic tests; I direct them and decide what is built and what is released (as of December 2026, no engineer outside the project has reviewed the code). This is an independent project. No university affiliation or endorsement is implied.
