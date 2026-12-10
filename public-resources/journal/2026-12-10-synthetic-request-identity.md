# Ask Mo — synthetic request identity exercise (10 December 2026)

[English research article](https://maboshanab.wordpress.com/2026/12/10/ask-mo-retry-versus-new-question-test/).

This single-session deterministic exercise is not a production design, model benchmark, user-traffic measure or a recommendation to cache across users. It tests strict equality, not semantic equivalence.

```js
const base = {"id":"r1","lang":"en","question":"What is the opening date?","rev":"v1"};
const classify = (old,r) => !r.id ? "REVIEW" : old.id !== r.id ? "NEW" : old.lang === r.lang && old.question === r.question && old.rev === r.rev ? "RETRY" : "CONFLICT";
const cases = [
  [
    "exact",
    {
      "id": "r1",
      "lang": "en",
      "question": "What is the opening date?",
      "rev": "v1"
    },
    "RETRY"
  ],
  [
    "language",
    {
      "id": "r1",
      "lang": "ar",
      "question": "What is the opening date?",
      "rev": "v1"
    },
    "CONFLICT"
  ],
  [
    "revision",
    {
      "id": "r1",
      "lang": "en",
      "question": "What is the opening date?",
      "rev": "v2"
    },
    "CONFLICT"
  ],
  [
    "new ID",
    {
      "id": "r2",
      "lang": "en",
      "question": "What is the opening date?",
      "rev": "v1"
    },
    "NEW"
  ],
  [
    "missing ID",
    {
      "id": "",
      "lang": "en",
      "question": "What is the opening date?",
      "rev": "v1"
    },
    "REVIEW"
  ]
];
for (const [name,input,expected] of cases) {
  const actual = classify(base,input);
  console.log(name,expected,actual);
  if(actual!==expected) throw new Error(name);
}
```

Executed on 10 December 2026: 5/5 expected classifications matched.

| Case | Expected | Actual |
|---|---|---|
| exact | RETRY | RETRY |
| language | CONFLICT | CONFLICT |
| revision | CONFLICT | CONFLICT |
| new ID | NEW | NEW |
| missing ID | REVIEW | REVIEW |

Sources: [GDS responsible AI panel summary, meeting 1 December, updated 4 December 2026](https://www.gov.uk/government/publications/gds-responsible-ai-advisory-panel-meeting-summaries/gds-responsible-ai-advisory-panel-summary-1-december-2026); [NIST AI 600-1, 26 July 2024](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence). Both independent public guidance; retrieved 10 December 2026. Neither endorses Ask Mo.
