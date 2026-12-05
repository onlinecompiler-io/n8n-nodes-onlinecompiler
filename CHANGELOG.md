# Changelog

## 0.1.3

- The API key link in the credential's description now carries `utm_source=n8n`, so sign-ups that come from n8n can be counted. No change to how the node runs.
- The example workflow (`examples/grade-coding-submissions.json`) now logs every attempt in a Grading attempts data table, created on the first run, and shows a pass page or a page that says which tests failed and why.

## 0.1.2

- The language list now loads when the node is used as an AI Agent tool. n8n loads that list without the node's base URL in tool mode, so it now uses the full API address.

## 0.1.1

- Published from GitHub Actions with npm provenance, as n8n requires for verified community nodes. No change to the node.

## 0.1.0

- First release: Run Code, Run Tests and List Compilers, with an OnlineCompiler.io API credential. Usable as an AI Agent tool.
