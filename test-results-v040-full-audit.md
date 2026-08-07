# STANDARDS.md v0.4.0 Full Document Audit — Cross-Model Comparison

> Audited: 2026-08-08
> Reviewers: Claude Opus 5, OpenAI GPT-5.6 Sol (via Codex CLI 0.146.0)
> Scope filter: Hatanaka (document owner) determined multimodal, CLAUDE.md, prefilling, structured output, tool definitions, prompt caching are OUT OF SCOPE for this document

---

## Consensus Findings (Both models agree)

### Must Fix — Factual Errors

| # | Issue | Section | Opus 5 | Codex |
|:--|:------|:--------|:-------|:------|
| F1 | CO-STAR "gold standard" is editorialized | §CO-STAR L271 | "widely adopted" に修正 | same |
| F2 | CoVe "becoming standard" は過大表現 | §CoVe L563 | "a recommended technique" に | same |
| F3 | CoD "reference standard method" は過大表現 | §CoD L614 | "an effective method" に | same |
| F4 | Translation template says "v2.0" | §Translation L1043 | v0.4.0 に修正 | same |
| F5 | README.md still says v0.3.0 | README.md | v0.4.0 に更新 | (not checked) |

### Should Fix — Technical Accuracy

| # | Issue | Section | Opus 5 | Codex |
|:--|:------|:--------|:-------|:------|
| T1 | `<thinking>` tag in prompt vs provider-native extended thinking — 区別がない | §SCoT L532 | 区別を明記すべき | "show all reasoning" は faithful な CoT ではない |
| T2 | `[Step N]` の優位性主張が根拠不足 | §Execution L438 | 過大主張、5-8行に凝縮 | "universal parser semantics" は存在しない |
| T3 | Delimiter は security boundary ではない | §Security L1013 | indirect injection 未対応 | delimiter で data/instruction 分離は不確実 |
| T4 | CoVe の自己検証は independent verification ではない | §CoVe L565 | (not flagged) | 外部エビデンスと人間レビューが必要 |

### Consider — Structure

| # | Issue | Opus 5 | Codex |
|:--|:------|:-------|:------|
| S1 | ToC が不完全（15セクション中10） | Fix | (not flagged) |
| S2 | "NEW" マーカーが陳腐化 | Remove | (not flagged) |
| S3 | Context Engineering セクションが後ろすぎる | Core Principles の直後に移動 | (not flagged) |

---

## Opus 5 Only — Unique Findings

| # | Issue | Assessment |
|:--|:------|:-----------|
| O1 | CO-STAR 帰属: GovTech 開発 → Sheila Teo がコンペで発表 | **Valid** — 修正すべき |
| O2 | L146 と L534 のモデルリスト不一致 | **Valid** — 統一すべき |
| O3 | Fable 5 がフロンティアモデルリストから漏れ | **Valid** — 追加 |
| O4 | CONTRIBUTING.md が GPT-4/Claude 3/Gemini 1.5 を参照 | **Valid** — 更新 |
| O5 | "LangChain" の言及が dated | **Minor** — 汎用表現に |
| O6 | RAG セクションが薄い（25行、コード中心） | **要判断** — expand or cut |
| O7 | Glass Box と SCoT が重複 | **Valid** — merge 検討 |
| O8 | CoT が全モデルでデフォルト実行は過大表現 (L534) | **Valid** — 要修正 |

## Codex Only — Unique Findings

| # | Issue | Assessment |
|:--|:------|:-----------|
| C1 | "Markdown is the industry standard" は普遍的ではない | **要検討** — "widely adopted convention" 程度に |
| C2 | "State everything explicitly" は agentic models に対して過度 | **要検討** — lean prompts の流れ |
| C3 | Python コード例の `:` は代入ではない、`"""` は docstring 位置依存 | **Valid** — 説明の正確性向上 |
| C4 | Triple-backtick のネストが invalid Markdown | **Valid** — 修正すべき |
| C5 | `# System` / `# User` は API ロールを作らない | **Valid** — 注記追加 |
| C6 | `{variables}` は値をバインドしない、scope は存在しない | **要検討** — convention vs mechanism の区別 |
| C7 | RAG コード例: `join()` に string 必須、`r.score` は non-portable | **Valid** — コード修正 |
| C8 | SemVer 0.y.z のセマンティクスが不正確 | **Valid** — 修正 |
| C9 | Function calling ≠ Structured Output（用語セクション） | **Valid** — 定義を分離 |
| C10 | CE が PE を subsumed は意見であり確定事実ではない | **要検討** — attribution/sourcing |

---

## Scope Decision Log

以下はレビュアーが "Missing" と指摘したが、ドキュメントオーナーがスコープ外と判断:

- Structured output / JSON mode / function calling → API 機能
- Tool definitions → API 機能
- Multimodal prompting → 範囲外
- Persistent context files (CLAUDE.md 等) → 別トピック
- Prefilling / assistant-turn priming → Few-shot の一種、API 層
- Prompt caching → インフラ層
- Temperature / sampling → API パラメータ
- Agent orchestration → 別ドキュメント
- Privacy / compliance → 別ドキュメント

---

## Priority Action Items

### P0 — Must fix (factual errors)
- [ ] F1-F5: 過大表現・バージョン参照の修正
- [ ] O1: CO-STAR 帰属修正
- [ ] C4: Triple-backtick ネスト修正
- [ ] C8: SemVer 0.y.z 説明修正

### P1 — Should fix (technical accuracy)
- [ ] T1: Extended thinking vs prompt-based CoT の区別を追記
- [ ] T2: `[Step N]` 主張を convention として再記述
- [ ] T3: Security セクション拡充（indirect injection）
- [ ] O8: CoT デフォルト実行の表現を修正
- [ ] C7: RAG コード例の修正
- [ ] C9: Function calling と Structured Output の定義分離

### P2 — Consider (structure / style)
- [ ] S1-S3: ToC 完成、NEW 除去、CE セクション移動
- [ ] O2-O3: モデルリスト統一、Fable 5 追加
- [ ] O4: CONTRIBUTING.md 更新
- [ ] C1-C2: "standard" / "explicit" の表現緩和を検討
- [ ] C5-C6: convention vs mechanism の区別を明確化
