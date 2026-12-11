# Ask Mo educational experiment — metric comparability
Executed 11 December 2026. Deterministic JavaScript fixture, synthetic records only. No live model or product calls.

```js
function compare(a,b) {
  const keys=["metric","period","unit","scope"];
  if(keys.some(k=>!a[k]||!b[k]) ||
     !Number.isFinite(a.value)||!Number.isFinite(b.value)) return "incomplete";
  if(keys.some(k=>a[k]!==b[k])) return "not-comparable";
  return a.value===b.value ? "match" : "conflict";
}
const a={metric:"students",period:"2026-12-10",unit:"people",scope:"course",value:985};
const cases=[
  [ {...a}, "match" ],
  [ {...a,period:"2026-12-11"}, "not-comparable" ],
  [ {...a,metric:"views"}, "not-comparable" ],
  [ {...a,scope:undefined}, "incomplete" ],
  [ {...a,value:986}, "conflict" ]
];
for(const [b,expected] of cases) {
  const actual=compare(a,b);
  console.log({expected,actual,pass:actual===expected});
}
```

Observed results from the run: 5/5 expected classifications matched. The values in the fixture are synthetic inputs, not a measurement of real course enrolments. Equal numbers and labels do not establish source accuracy, independence, unique-person counts or truth. Scope strings and dates are deliberately exact for the teaching example, not a production normalization system. In a real comparison verify source provenance, observation time, population and definitions. Future bilingual test proposal: see whether English/Arabic summaries preserve the metric and distinguish enrolment from readership.

[Published educational article](https://maboshanab.wordpress.com/2026/12/11/ask-mo-metric-comparability-synthetic-test/).
[NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence), 26 July 2024; checked 11 December 2026. Broader voluntary risk guidance, not certification of the fixture.
