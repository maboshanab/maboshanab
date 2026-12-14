# Ask Mo educational notebook — revisions versus events (14 December 2026)

A deterministic comparison exercise, not a test of a live AI model or service. All borough records below are fictional. The rule set illustrates why revision status and time period must be carried through a summary. It does not determine whether differences are statistically significant, resolve competing sources, or establish causation.

```js
const classify = (a,b)=>{const keys=["metric","period","geography","unit"];if([a,b].some(x=>[...keys,"release","value"].some(k=>x[k]===undefined||x[k]===null||x[k]==="")))return "missing";if(["metric","geography","unit"].some(k=>a[k]!==b[k]))return "not comparable";if(a.period!==b.period)return a.release==="final"&&b.release==="final"?"time comparison":"review release status";if(a.release==="provisional"&&b.release==="final")return "same-period revision";return a.value===b.value?"same observation":"review conflict"};
const cases = [
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "provisional",
      "value": 120
    },
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    "same-period revision"
  ],
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    {
      "metric": "casualties",
      "period": "2026",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 110
    },
    "time comparison"
  ],
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough B",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    "not comparable"
  ],
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "collisions",
      "release": "final",
      "value": 116
    },
    "not comparable"
  ],
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    {
      "metric": "casualties",
      "period": "2026",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "provisional",
      "value": 116
    },
    "review release status"
  ],
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 117
    },
    "review conflict"
  ],
  [
    {
      "metric": "casualties",
      "period": "2025",
      "geography": "fictional borough A",
      "unit": "people",
      "release": "final",
      "value": 116
    },
    {
      "metric": "casualties",
      "period": "2025",
      "geography": null,
      "unit": "people",
      "release": "final",
      "value": 116
    },
    "missing"
  ]
];
for (const [a,b,expected] of cases) {
  const actual=classify(a,b);
  if(actual!==expected) throw Error(actual+" != "+expected);
  console.log(actual);
}
```

Executed on 14 December 2026: 7/7 cases matched the expected result. The categories are same-period revision; time comparison; not comparable; not comparable; review release status; review conflict; missing.

Reading: [DfT provisional 2025 results, 28 May 2026](https://www.gov.uk/government/statistics/reported-road-casualties-great-britain-provisional-results-2025/reported-road-casualties-in-great-britain-provisional-estimates-2025) and [final results, 30 July 2026](https://www.gov.uk/government/statistics/reported-road-casualties-great-britain-final-results-2025). General AI evaluation context: [NIST AI 600-1, 26 July 2024](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence).

Arabic teaching note: عندما يتغير الرقم في إصدار نهائي لنفس الفترة، فهذا تحديث للبيانات لا حدث جديد. يجب التحقق من الفترة والمكان ووحدة القياس ونوع الإصدار قبل إجراء المقارنة. المثال تعليمي وليس اختباراً لخدمة ذكاء اصطناعي مباشرة.
