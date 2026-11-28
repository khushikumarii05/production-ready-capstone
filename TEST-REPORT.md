# Test report

## Automated test suite

Run from the project root:

```bash
npm install
npm test
```

The API integration tests in `tests/api.test.js` cover the health route, internship listing/filtering, detail lookup, and application validation/submission behavior.

## Static syntax check

Run:

```bash
npm run check
```

## Evidence status

This repository includes the automated test suite and commands required to produce local test evidence. Test results must be generated in the target environment after dependencies are installed; this document intentionally does not claim a pass result before that run.

Record the date, Node.js version, command output, and any failures here after executing the suite.
