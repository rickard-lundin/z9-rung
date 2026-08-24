# The z9 Rung

A design note on respacing a map renderer's level-of-detail tiers.

- **Read it:** https://rickard-lundin.github.io/z9-rung/
- **PDF:** [z9-rung.pdf](z9-rung.pdf)

Four draw tiers against a nineteen-step camera. The fix that was asked for was
z3–z15; the fix that is actually free is one new tier at z9, because z9 is
already a rung in the served tile pyramid.
