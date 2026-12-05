# 12. Glossary

| Term | Meaning in this project |
|------|------------------------|
| Admin | The role that manages users, products, markets and settings, and deletes records. The mess manager or household head |
| Member | The role that logs prices, edits its own records, and keeps its own basket |
| Alert level | The label of a price record: Normal, Watch or Spike |
| Spike | A price that fires both the z-score rule and the percent rule |
| Watch | A price that fires exactly one of the two rules. Also the highest level when there is no reference price |
| z-score | The number of sample standard deviations a price is above the mean of its history |
| History | The prices of the same product dated on or before a record, excluding the record itself |
| Reference price | The official price for a product, taken from the TCB list. Empty until the Admin sets it |
| TCB | Trading Corporation of Bangladesh. It publishes the daily market price list |
| Perishable | A product whose price moves more. It uses looser limits |
| Cheapest market | The market with the lowest average price of a product over the recent window |
| Recent window | The number of days, ending today, used for the cheapest market and the basket. 14 by default |
| Basket | The list of product quantities of one user, with one weekly budget |
| Best single market | The market where the whole basket costs least, if the market prices every item |
| Split plan | Each item bought at its own cheapest market. The saving is measured against the best single market |
| Budget status | Within budget, Close to budget or Over budget, based on the share of the budget that the basket uses |
| Weekly report | A text file that compares the 7 days to a date with the 7 days before |
| Tk | Taka, the currency unit used in the code and the screens |
| Bangla name | The name of a product in Bangla script, shown with the English name |
| Sample data | Illustrative, generated prices for a first run and for demos. Not real market prices |
| BazarError | The base exception of expected mistakes. The message is shown to the user |
| PBKDF2 | Password-based key derivation function. The app uses it with HMAC and SHA-256 to hash passwords |
| Salt | Random bytes added to a password before hashing, so equal passwords give different hashes |
| Safe write | Writing a file to a temporary name first, then replacing the old file |
| Tk and Tkinter | The Tk windowing toolkit, and the Python module that wraps it |
| NumPy | The Python package for arrays and statistics |
| arc42 | The architecture documentation template used in this folder |
| ADR | Architecture Decision Record. A short note on one decision |
| RTM | Requirements traceability matrix. Links each requirement to design, code and tests |

Previous: [11. Risks and technical debt](11-risks-and-technical-debt.md).
