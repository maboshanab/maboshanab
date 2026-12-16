# Educational experiment — evidence state (16 December 2026)

Synthetic input only. A claim of connection without a document is unverified; a document supporting a connection is documented-connected, not independently confirmed; a document supporting a plan is documented-plan. Missing or unknown evidence remains unverified. The flag represents presence, not authenticity.

```js
(state,doc)=>!doc?"unverified":state==="connected"?"documented-connected":state==="planned"?"documented-plan":"unverified"
```

Executed in JavaScript: 5/5 matches.

| State | Document present | Expected | Actual |
|---|---|---|---|
| connected | false | unverified | unverified |
| connected | true | documented-connected | documented-connected |
| planned | true | documented-plan | documented-plan |
| planned | false | unverified | unverified |
| unknown | true | unverified | unverified |

Not a model benchmark or evidence of released functionality. The next educational exercise is to compare equivalent English/Arabic summaries against these labels. No customer data.
