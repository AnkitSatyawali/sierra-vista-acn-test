# AI-usage note (≤150 words)

**Tools:** an IDE coding agent for profiling the data, scaffolding FastAPI, the SQLite schema, the
tests and the docs.

**Rejected output:** the first priority rule ranked a member whose last outcome was `wrong_number`
near the top, with just a "phone flagged" note. I noticed it while spot-checking the real worklist
output: rank 2 for Dube N. was a wrong-number member. Calling a known-bad number wastes one of
about 31 daily calls, so wrong-number members are now excluded and sent to contact repair. A test
covers this. I also rejected putting names in GET query strings for search, because they would
leak into URLs and logs. Search uses a POST body instead.

**Done myself:**
- the merge-rule decisions: event time over arrival time, sticky opt-out and deceased flags,
  fail-safe on missing prefs, and a later snapshot overriding a claim
- the cool-off windows
- verifying data issues against the raw files
- reviewing every test assertion against the expected business outcome
