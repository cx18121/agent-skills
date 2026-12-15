---
name: plain-writing
description: Revise prose for clarity, or draft a document in Charlie's plain style. Not for routine replies or code.
---

# Plain writing

Write clear, unambiguous prose that preserves the author's voice and technical precision.

When a draft may be machine-written or reads as generated, read [references/ai-tells.md](references/ai-tells.md) first and strip those patterns before finishing.

## Rules

1. **Preserve facts and uncertainty.** Keep measurements, attributions, limits, and claim status intact. Never turn an estimate into a measured result or a suggestion into a decision.
2. **Match the register.** Plain means clear, not casual. Keep docs, READMEs, and articles technical, and retain every specific a reader acts on (real symbol, file, flag, and command names—never synonyms).
3. **Write about the subject.** Keep verification notes, caveats, and status updates in your reply to Charlie, never in reader-facing text.
4. **One thought per sentence.** Split cramped sentences while keeping explanations complete. Vary sentence length so prose reads naturally.
5. **Remove ambiguity.** Name the actor doing the work. Make every `it`, `they`, and `this` point to one obvious antecedent. Call each concept by one name everywhere, define unfamiliar terms on first use, and break up long noun strings.
6. **Clean punctuation.** Lead with the answer. In prose, use periods instead of em or en dashes, semicolons, or colons joining clauses. Write ranges with `to`. Preserve code, URLs, exact quotations, and useful lists.
7. **Cut padding.** Remove empty emphasis, repeated explanations, and lists padded to three items for rhythm.

Done when a newcomer can read every sentence once without re-reading for what a pronoun refers to, what is verified versus assumed, or why a clause is there.

## Example

Before: The feature index is like a card catalog that the optimizer can flip through.

After: The feature index is a list of named features. The optimizer can look up which feature matches a request.
