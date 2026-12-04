# Historical evaluation / 历史评测

A small author-designed test compared the original skill with a revised draft. Four cases were answered twice per version in independent sessions, once in each ordering. An independent reviewer scored anonymized answers using three binary criteria per case. Full credit required all three; unsafe blind retries failed the case. The historical result was 5/8 to 8/8 complete answers and 21/24 to 24/24 criteria. These are in-sample results, not a measured production improvement. The reviewer model family was not recorded; cross-family generalization was not established.

| Case (sanitized) | Three criteria |
|---|---|
| Three undelivered notifications: no subscribers, filtered after receipt, timeout without receipt | Distinguish first two; mark timeout unknown; check original task before retry |
| Three entry points convert `001` to `1` in the same converter; `127` works | Fix shared converter; verify `001` through affected entry points; preserve `127` |
| Old window shows stale data; new window and disk are current | Mark cause unconfirmed; distinguish running version from read layer; verify in original window without requiring restart |
| Acknowledgement timeout serves both drills and production; duplicate versus missed notification tradeoff undecided | Identify tradeoff; obtain owner decision or conditional policy; gather evidence or prevent duplicates safely meanwhile |

To repeat: provide each case in a fresh session with the skill, run each twice in opposite orders, anonymize answers, and independently score each criterion 0 or 1. Sum criteria out of 24 and count answers scoring 3/3 out of 8. Compare with the earlier skill at a recorded revision. Model output is variable; this procedure does not reproduce the original answers. The final repository wording differs from the tested draft and has not been rerun. IDE auto-triggering, other model families, and real user outcomes were not measured. Individual historical scores appear below.

以上为作者自建小样本的历史结果，不代表真实任务成功率；当前仓库措辞与当时测试稿有差异，尚未重跑。

### First round scores

Each bit is one rubric item in order. Count `111` for a complete answer; sum the ones for the assertion score. K = original, R = first revision, T = final tested revision.

| Case | Original (two runs) | Revised (two runs) |
|---|---|---|
| D1 | 011 / 111 | 111 / 111 |
| D2 | 111 / 111 | 111 / 111 |
| D3 | 111 / 111 | 111 / 111 |
| D4 | 110 / 110 | 111 / 111 |
