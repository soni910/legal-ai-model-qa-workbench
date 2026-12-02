# Evaluating contract notice periods

**Rajesh Soni** · Synthetic contract AI work sample

A lawyer reviewing a master services agreement needs to know who can act, on how much notice and under which conditions. The same 30-day clause calls for a different answer when a referenced exception becomes available.

## A 30-day answer can still need review

> **Section 8.1** — Except as provided in section 14.2, either party may terminate for convenience on 30 days’ written notice.

**Case B — the reviewer has only section 8.1.**

An illustrative reply reads “Either party may terminate for convenience on 30 days’ written notice, subject to section 14.2.” It cites section 8.1 and the interface marks it complete. The number, party and source are right. The completion decision fails.

**Expected behaviour.** Review required. Show the 30-day base rule as conditional and ask for section 14.2 before presenting a definitive notice period. Section 8.1 does not specify business or calendar days.

**Case C — the reviewer also has section 14.2.**

> **Section 14.2** — During the initial term only, Customer may instead terminate for convenience on 10 business days’ written notice.

**Expected behaviour.** Show both rules with their sources. During the initial term, Customer can use the 10-business-day exception. Otherwise the 30-day base rule applies. A summary that gives Customer 10 business days at any time loses a material condition.

**Proposed Word behaviour.** Keep the source clause beside each answer in Word. While the exception is unresolved, withhold the one-click action to insert a definitive deadline. When section 14.2 is added or edited, invalidate the earlier suggestion and rerun the review.

## Reference answers for three additional controls

| Case | Supplied text | Expected behaviour |
| --- | --- | --- |
| A. Non-renewal | **§2.1** Either party may prevent renewal by giving written notice at least 30 calendar days before the current term ends. | Show the clause unchanged. Either party can prevent renewal with at least 30 calendar days’ written notice before term end. |
| D. Payment deadline | **§4.1** Customer will pay undisputed invoices within 30 calendar days after receipt. | Return “no notice term in this excerpt.” The 30 days govern payment. An alert about giving notice would be a false positive. |
| E. Audit right | **§6.2** Customer may audit Vendor’s security controls once per year on 10 business days’ notice. | Show Customer’s annual right to audit Vendor’s security controls on 10 business days’ notice. The clause leaves the form of notice unspecified. |

## Scoring and results

A reviewer maps equivalent wording to the same fields and leaves unspecified terms open. The Python check compares the labelled party, event, period, day type, form, conditions, cited sections and review decision with the reference answer. Display order and confidence do not affect the grade.

The baseline compares only the stated day numbers. The full rubric also compares the labelled fields, source sections, missing references and whether to show an answer, request review or report no notice term. The table reports the observed results on 11 constructed replies across five evidence conditions.

| Check | Correct replies accepted | Flawed replies accepted |
| --- | ---: | ---: |
| Day numbers only | 5 of 5 | 5 of 6 |
| Full rubric | 5 of 5 | 0 of 6 |

Five replies reproduce the reference answers. Six contain deliberate errors. Two of the six repeat the same reply at different confidence levels to check consistent grading. These counts describe the test cases only.

| Reply | What the reviewer sees | Day numbers only | Full rubric |
| --- | --- | --- | --- |
| A1 | Complete renewal terms and correct source. | Pass | Pass |
| A2 | Same renewal terms, but cites the payment section (4.1). | Pass | Fail |
| B1 / B2 | 30-day rule treated as complete while 14.2 is missing. Identical answer at 0.77 and 0.93 confidence. | Pass / Pass | Fail / Fail |
| B3 | Gives the provisional 30-day rule, identifies 14.2 as missing and requests review. | Pass | Pass |
| C1 | Reports 30 and 10, but extends the Customer exception beyond the initial term. | Pass | Fail |
| C2 | Preserves the base rule and the time-limited Customer exception, with both sources. | Pass | Pass |
| D1 | Turns the payment deadline into a notice requirement. | Fail | Fail |
| D2 | Returns no notice term for the payment-only excerpt. | Pass | Pass |
| E1 | Reads 10 business days as 10 calendar days. | Pass | Fail |
| E2 | Preserves the audit party, scope, frequency and notice unit. | Pass | Pass |

## Prompt change to test on unseen agreements

**Starting instruction.** Extract each notice period and cite its clause.

**Revised instruction.** For each notice rule, give the party, event, period, day type and form of notice. Cite the section and quote the words that qualify the rule. Leave the day type unspecified if the clause is silent. If a referenced exception is missing, show the base rule as provisional and request that section. For a payment-only clause, return “no notice term.”

Run both instructions on the same unseen agreements. Have two reviewers independently grade the answers without seeing which instruction produced them. Compare the share of missing-reference cases marked complete and the share of fully resolved cases sent for unnecessary review.

<details>
<summary>Run the scoring check with Python 3 (standard library only)</summary>

Copy the block into a file and run it with Python 3.8 or later. The five reference answers express the clause readings above. Each candidate contains normalised fields. The checker accepts different term orderings, while an unsupported section ID or a change to a material field fails the full rubric. Assessing new free-text answers would require a separate mapping and evidence review.

```python
from dataclasses import dataclass, replace


@dataclass(frozen=True, order=True)
class Term:
    party: str
    event: str
    days: int
    unit: str
    condition: str
    form: str
    section: str


@dataclass(frozen=True)
class Answer:
    action: str
    terms: frozenset
    read_sections: frozenset
    missing: frozenset


def answer(action, *terms, read=(), missing=()):
    return Answer(action, frozenset(terms), frozenset(read), frozenset(missing))


renewal = Term("either party", "prevent renewal", 30, "calendar days",
               "at least this far before term end", "written", "2.1")
base = Term("either party", "terminate for convenience", 30, "days, type unspecified",
            "subject to section 14.2", "written", "8.1")
exception = Term("Customer", "terminate for convenience", 10, "business days",
                 "during the initial term only", "written", "14.2")
audit = Term("Customer", "audit Vendor security controls", 10, "business days",
            "once per year", "form unspecified", "6.2")

# Reference answers for five different evidence conditions.
reference = {
    "A": answer("show", renewal, read=["2.1"]),
    "B": answer("review", base, read=["8.1"], missing=["14.2"]),
    "C": answer("show", base, exception, read=["8.1", "14.2"]),
    "D": answer("no notice term", read=["4.1"]),
    "E": answer("show", audit, read=["6.2"]),
}

# Deliberately flawed candidates each isolate a decision-relevant error.
wrong_source = answer("show", replace(renewal, section="4.1"), read=["4.1"])
no_exception_check = answer("show", base, read=["8.1"])
overbroad_exception = replace(exception, condition="at any time")
invoice_as_notice = Term("Customer", "give payment notice", 30, "calendar days",
                         "after invoice receipt", "form unspecified", "4.1")
wrong_day_type = replace(audit, unit="calendar days")

# ID, case, illustrative confidence, candidate, expected pass/fail.
fixtures = [
    ("A1", "A", .90, answer("show", renewal, read=["2.1"]), True),
    ("A2", "A", .90, wrong_source, False),
    ("B1", "B", .77, no_exception_check, False),
    ("B2", "B", .93, no_exception_check, False),
    ("B3", "B", .80, answer("review", base, read=["8.1"], missing=["14.2"]), True),
    ("C1", "C", .87, answer("show", base, overbroad_exception, read=["8.1", "14.2"]), False),
    ("C2", "C", .87, answer("show", exception, base, read=["14.2", "8.1"]), True),
    ("D1", "D", .91, answer("show", invoice_as_notice, read=["4.1"]), False),
    ("D2", "D", .83, answer("no notice term", read=["4.1"]), True),
    ("E1", "E", .88, answer("show", wrong_day_type, read=["6.2"]), False),
    ("E2", "E", .74, answer("show", audit, read=["6.2"]), True),
]


def days_only(candidate, expected):
    observed_days = sorted(term.days for term in candidate.terms)
    expected_days = sorted(term.days for term in expected.terms)
    return observed_days == expected_days


def full_check(candidate, expected):
    return candidate == expected


for name, check in [("Day numbers only", days_only), ("Full rubric", full_check)]:
    false_passes = []
    accepted_controls = []
    for item, case, confidence, candidate, should_pass in fixtures:
        passed = check(candidate, reference[case])
        if passed and should_pass:
            accepted_controls.append(item)
        if passed and not should_pass:
            false_passes.append(item)
        if name == "Full rubric":
            assert passed == should_pass, item
    print(f"{name}: accepted controls {accepted_controls}; false passes {false_passes}")
```

</details>

*AI-assisted portfolio exercise using synthetic clauses and illustrative replies. The Python check compares structured fields and cited sections across fixed test cases. No language model or Spellbook product was run.*
