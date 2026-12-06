# lex-dashboard

Read-only snapshot dashboard for four paper-trading strategies.

- index.html : static page
- config.js  : public data source URL
- data.js    : inline fallback snapshot (if any)

Data is refreshed by a local job every 15 minutes and published to Appwrite Storage.
