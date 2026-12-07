# Synthetic citation metadata validation — 7 December 2026

Companion to [Ask Mo research article](https://maboshanab.wordpress.com/2026/12/07/ask-mo-six-case-citation-validator/). Original fictional records, no user data. The following exact rule logic was executed and six expected classifications matched.

```js
const sources = {S1:{date:"2026-12-01",value:"open"},S2:{date:"2026-12-02",value:"unknown"}};
const rows = [
["A","S1","2026-12-01","open","attributed"],
["B","S1","","open","missing-date"],
["C","S9","2026-12-01","open","unknown-source"],
["D","S1","2026-12-01","closed","value-conflict"],
["E","S1","2026-11-30","open","date-conflict"],
["F","S2","2026-12-02","unknown","attributed"]
];
function classify([id,source,date,value]) {
  return !sources[source]?"unknown-source":!date?"missing-date":
    date!==sources[source].date?"date-conflict":
    value!==sources[source].value?"value-conflict":"attributed";
}
console.table(rows.map(r=>({id:r[0],expected:r[4],actual:classify(r),pass:classify(r)===r[4]})));
```

Observed A–F: attributed, missing-date, unknown-source, value-conflict, date-conflict, attributed. All six matched on 7 December. An attributed unknown is not an assertion of certainty. A toy rule checker is not a live model, semantic fact-checker or measure of Ask Mo production performance. Next: blind bilingual paraphrase tests and deliberately incorrect source records, with false-pass/false-failure counts. Background: [NIST AI 600-1](https://doi.org/10.6028/NIST.AI.600-1), 26 July 2024.