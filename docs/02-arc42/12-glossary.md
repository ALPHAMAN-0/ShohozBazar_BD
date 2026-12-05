# 12. Glossary

Terms are sorted alphabetically. Domain terms come from the code and the README. The acronyms
are the ones used in these docs.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short record of one decision, with its options and reasons |
| Admin | The role that manages users, products, markets and settings, and deletes records. The mess manager or the household head |
| Alert level | The label of a price record: Normal, Watch or Spike |
| arc42 | The architecture documentation template used in section 2 of these docs |
| BazarError | The base exception of expected mistakes. Its message is shown to the user |
| Basket | The list of product quantities of one user, with one weekly budget |
| Bangla name | The name of a product in Bangla script, shown with the English name |
| Best single market | The market where the whole basket costs least, if the market prices every item |
| Budget status | Within budget, Close to budget or Over budget, based on the share of the budget that the split-plan total uses |
| C4 model | The model that shows the architecture at four zoom levels (context, container, component, code), plus deployment |
| Cheapest market | The market with the lowest average price of a product over the recent window |
| History | The prices of the same product dated on or before a record, excluding the record itself |
| Manager | `BazarManager`, the object that holds the data in memory and enforces the rules and permissions |
| Member | The role that logs prices, edits its own records and keeps its own basket |
| MADR | Markdown Architectural Decision Records, the ADR format used here |
| NumPy | The Python package for arrays and statistics |
| PBKDF2 | Password-based key derivation function. The app uses it with HMAC and SHA-256 to hash passwords |
| Perishable | A product whose price moves more. It uses looser alert limits |
| Recent window | The number of days, ending today, used for the cheapest market and the basket. 14 by default |
| Reference price | The official price of a product, taken from the TCB list. Empty until the Admin sets it |
| RTM | Requirements traceability matrix. It links each requirement to its design, its code and its tests |
| Safe save | Writing a file to a temporary name first, then replacing the old file (see ADR-0007) |
| Salt | Random bytes added to a password before hashing, so equal passwords give different hashes |
| Sample data | Illustrative, generated prices for a first run and for demos. Not real market prices |
| Spike | A price that fires both the z-score rule and the percent rule |
| Split plan | Each item bought at its own cheapest market. The saving is measured against the best single market |
| Taka (Tk) | The currency unit used in the code and the screens |
| TCB | Trading Corporation of Bangladesh. It publishes the daily market price list |
| Tk and Tkinter | Tk is the windowing toolkit, and Tkinter is the Python module that wraps it |
| Watch | A price that fires exactly one of the two rules. Also the highest level when there is no reference price |
| Weekly report | A text file that compares the 7 days to a date with the 7 days before |
| z-score | The number of sample standard deviations a price is above the mean of its history |
