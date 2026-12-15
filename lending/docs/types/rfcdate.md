# RFCDate

`types.RFCDate` wraps a date and serialises it to JSON as a `YYYY-MM-DD` string. The constructor takes a `Date` or a `YYYY-MM-DD` string.

## Usage

```typescript
const d1 = new RFCDate(new Date());

const d2 = new RFCDate("2019-01-01");
```