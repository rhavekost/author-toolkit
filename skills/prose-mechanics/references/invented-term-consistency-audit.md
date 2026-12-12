# Invented-Term Consistency Audit Reference

Reads canonical invented terms from `invented-terms.txt` (one per line,
exact casing/hyphenation as it should appear — e.g. `the Ledger`) and
flags every occurrence whose casing doesn't match exactly.

## What This Catches
Capitalization drift only. If the canonical form is "the Ledger", this
audit flags "the ledger" and "The ledger" (case mismatches on an exact
word match). **Note:** Spelling variants (e.g. "Ledgar" vs "Ledger") and
hyphenation differences (e.g. "well-lit" vs "well lit") are NOT detected
— only exact-text case mismatches on literal term matches.

## What This Does NOT Catch
Terms not in the config file. If working inside a novel repo that has a
structural story bible, `invented-terms.txt` can be seeded from the
bible's character/place/object names.

## Running the Audit
Ask the author for their canon list (or build one from the story bible's character, place and object names) and scan manually.
