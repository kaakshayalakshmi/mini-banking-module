# NexaBank — Mini Banking Module
React branch banking demo for teller operations. Eight screens: login, new customer, customer list/view, new account, account list/view, transaction.

## Run
Serve the repository root with any static HTTP server or GitHub Pages (main / root). React 18 and HTM load from esm.sh; internet access is required. Hash routing prevents deep-link 404s on static hosting. HTM is a browser-native JSX-like template syntax, not compiled JSX. No build artifacts or node_modules are committed.

## Concepts
Props, useState, useEffect, useMemo, useCallback, useContext, custom useBank hook. JSON seed data, simulated 500ms API delay, browser localStorage persistence. Balances are integer paise. Transfers validate distinct accounts, positive amounts and sufficient funds.

## Demo only
Use fictional data. Teller name login is not secure authentication. Data is local to each browser; no real banking backend. Clear site data to reset.
