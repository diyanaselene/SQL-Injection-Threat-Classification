# Course Alignment (COSC 3364)

How the project links to the COSC 3364 lecture slides (Pearson decks). Quotes are from the slide text or speaker notes. The code examples on Ch. 5 slides 16 and 18 are images, so they were copied from the rendered slides.

## Project part → course material
| Project part | Course material | Short quote |
|---|---|---|
| What SQLi is | Ch. 5 slide 13 | "Sends malicious SQL commands to the database server"; "Most common attack goal is bulk extraction of data" |
| Ending a string with `--` (prompt style hint, end-of-line comment) | Ch. 5 slides 15, 18 | "prematurely terminating a text string and appending a new command … with a comment mark “- -”" |
| Input locations in the prompt | Ch. 5 slide 17 (*SQLi Attack Avenues*) | user input, server variables, second-order injection, cookies, physical user input |
| **union_based** | Ch. 5 slide 18, inband (UNION itself is not named) | "Uses the same communication channel for injecting SQL code and retrieving results. The retrieved data are presented directly in application webpage" |
| **boolean_based** | Ch. 5 slide 19 blind SQLi, and slide 18 tautology | "The attacker asks the server true/false questions"; tautology "injects code in one or more conditional statements so that they always evaluate to true" |
| **error_based** | Ch. 5 slide 19, illegal/logically incorrect queries; slide 22 | "gather important information about the type and structure of the backend database"; "attacks based on forcing errors in the database management system" |
| **time_based** | Ch. 5 slide 19 (timing variant; delays are not on the slides) | blind SQLi infers the answer from whether "the page differs" |
| **out_of_band** | Ch. 5 slide 20 and notes | "Data are retrieved using a different channel"; "an email with the results of the query is generated and sent to the tester" |
| Rule labeler | Ch. 5 slide 23; Ch. 8 slide 13 | signature detection "attempts to match specific attack patterns"; "Signature/heuristic detection … Can only identify known attacks" |
| Generator | Ch. 5 slide 23 (code analysis) | a test suite "designed to generate a wide range of SQLi attacks" |
| XGBoost model | Ch. 8 slides 13-15 | "Machine-learning" approaches "automatically determine a suitable classification model from the training data" (slide 14) |
| Demo examples | Ch. 5 slide 16 (*SQLi Example*), slide 18 | `Boston'; DROP table OrdersTable--` (piggybacked query; the slide's query also uses `Redmond`); `' OR 1=1 --` (tautology) |
| Demo safe lookup | Ch. 5 slide 22 | the "parameterized query insertion" countermeasure; the slide 16 example shows the unsafe string-built query |

## Where the project differs
* The five classes come from the real dataset, not the slides. The course groups SQLi as inband (slide 18), inferential (slide 19) and out-of-band (slide 20).
* Tautology (inband) and blind SQLi (inferential) share one class, boolean_based, because they look the same and the dataset groups them.
* End-of-line comments (slides 15, 18) appear in every class, so they are not a class. Piggybacked queries (slides 16, 18) have no label in the dataset, so the rules give the slide 16 example no class.
* The rules use error functions, delay functions and DNS/HTTP/SMB functions that the slides do not list. Email rules were added to match the slide 20 example.
* Ch. 8 slide 14 lists machine learning under anomaly detection. Here it is a supervised classifier of known attack types.

## Label check result (notebook 04)
Union 99.0% and time 93.3% of real labels match the rules, boolean 54.9%, error 0.9% and out-of-band 0.7%. So the dataset's error-based and out-of-band rows rarely fit the slide 19-20 definitions.

Other references: [OWASP](https://owasp.org/www-community/attacks/SQL_Injection), [PortSwigger](https://portswigger.net/web-security/sql-injection), [sqlmap](https://github.com/sqlmapproject/sqlmap/wiki/Techniques).
