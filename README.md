# TunisPOS · Tableau

The shop owner's phone dashboard, opened from the **@TunisPOS_bot** Telegram bot ("Ouvrir le tableau").

- One static page (`index.html`), served by GitHub Pages. No data is stored here.
- The page asks the TunisPOS relay for the figures with Telegram's signed `initData`; the relay checks the signature
  with the bot key and only returns the shops linked to that Telegram account.
- The shop PC sends its figures to the relay every 15 minutes and with each evening report.

© 2026 TunisPOS
