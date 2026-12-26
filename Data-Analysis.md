# Data Analysis

> **NOTE:** This page is about versions after `v3.0.0`.

The bot writes three files for your analysis. They contain **no Telegram IDs and no names**; a person is only identified by the participant number.

| File | Content | Key |
|------|---------|-----|
| `participants.csv` | One row per participant: status, times of subscribing and unsubscribing, condition, wake-up time, number of prompts | `participant` |
| `prompts.csv` | One row per prompt, also if it was not sent: survey, planned and actual time, status, error text, complete link, deletion, reminder and its answer | `prompt` (and `participant`) |
| `codebook.csv` | Meaning, format and possible values of every column | – |

## Get the Files

**At any time**, also while the bot is running. Open a terminal in the folder of the bot:

```bash
python bot.py config/config.yml --export analysis
```

```powershell
.\Survey-Bot.exe config\config.yml --export analysis
```

`analysis` is the name of the folder. The bot creates it if necessary and replaces files of an earlier export.

**Every day automatically**, or **in Telegram**:

```yaml
analysisExport:
  dailyTime: "03:00"         # every day into export/analysis/<date>/
  adminIds: [123456789]      # these people can request the files with /export
  separator: ";"             # default; or "," or "\t" (tab)
```

Every line is optional. You find a Telegram ID in the operator console (key `p`) once the person has subscribed.

> **NOTE:** With `/export`, the files are transferred through Telegram and stay in the chat. Check whether your data protection concept allows this.  
> **NOTE:** `/help` shows the command `/export` only to the people in `adminIds`. It is not in the menu of the chat.  
> **NOTE:** Participants who send `/export` get the usual answer to unknown messages.

## Store the Two Keys in SoSci Survey

Use this form of link:

```yaml
url: "https://www.soscisurvey.de/yourproject/?q=daily&r={participant}&prompt={prompt}"
```

- `q` is the name of the questionnaire.
- `r` is stored by SoSci Survey automatically, in the variable `REF`. You do not have to prepare anything.
- For `prompt`, create a question of the type *Device and Transmitted Variables*, enter `prompt` as the name of a POST/GET variable, and put the question on the first page of the questionnaire. Its variable in the data set is called `PR01_01` below; use the name of your project.

Open one link of the bot before the study starts and check that both values are in the data set.

## Merge the Files

Connect the answers with `prompts.csv` by the **prompt ID**, and the result with `participants.csv` by the **participant number**. Start from `prompts.csv`: then prompts without an answer stay in the data, which you need for the compliance.

> **NOTE:** Read the participant number as **text**. Otherwise `04711` becomes `4711` and no longer matches.

### R

```r
# Files of the bot. All columns are read as text first, so that 04711 does not become 4711.
read_bot <- function(file) {
  data <- read.csv2(file, fileEncoding = "UTF-8-BOM", colClasses = "character", na.strings = "")
  type.convert(data, as.is = TRUE, tryLogical = FALSE) |>
    transform(participant = data$participant)
}
participants <- read_bot("analysis/participants.csv")
prompts      <- read_bot("analysis/prompts.csv")

# Answers of the survey tool. PR01_01 is the variable that stores the prompt ID.
answers <- read.csv2("sosci.csv", colClasses = c(REF = "character"))

# One row per prompt. Prompts without an answer stay in the data (all.x = TRUE).
data <- merge(prompts, answers, by.x = "prompt", by.y = "PR01_01", all.x = TRUE)
data <- merge(data, participants, by = "participant", suffixes = c("", "_person"))

data$answered <- !is.na(data$CASE)
time <- function(x) as.POSIXct(sub(":(\\d\\d)$", "\\1", x), format = "%Y-%m-%dT%H:%M:%S%z")
data$delay_seconds <- as.numeric(difftime(time(data$sent_at), time(data$planned_at), units = "secs"))

# Compliance: share of answered prompts per person, only of links that were sent
aggregate(answered ~ participant, data[data$status == "sent", ], mean)
```

This needs R 4.3 or newer. If you use the R function that SoSci Survey offers for its data, use its result as `answers`.

### SPSS

1. *File > Import Data > CSV Data*: open `prompts.csv`, separator `;`, encoding UTF-8. Set the type of `participant` to *String* and of `prompt` to *Numeric*. Do the same with `participants.csv`.
2. Open the data set of your survey tool and rename the variable with the prompt ID to `prompt`.
3. Sort and merge. Both keys need the same name, type and width in both files:

```spss
DATASET ACTIVATE answers.
SELECT IF NOT MISSING(prompt).
SORT CASES BY prompt.
DATASET ACTIVATE prompts.
SORT CASES BY prompt.
MATCH FILES /FILE=prompts /IN=in_prompts /FILE=answers /IN=answered /BY prompt.
SORT CASES BY participant.
MATCH FILES /FILE=* /TABLE=participants /BY participant.
EXECUTE.
```

`participants` must be sorted by `participant` as well. If somebody filled out the same link twice, SPSS warns about a duplicate key; decide first which answer counts.

### Excel

1. *Data > From Text/CSV*, choose `prompts.csv`, then *Transform Data*, and set the type of the column `participant` to *Text*. Load `participants.csv` and the data of your survey tool in the same way.
2. In the sheet with the prompts, look up a value of the survey data by the prompt ID, for example the variable in column `F` (prompt IDs in column `B`):
   `=XLOOKUP(A2; survey!B:B; survey!F:F; "")` (German Excel: `=XVERWEIS(...)`)
3. Look up values of `participants.csv` by the participant number in the same way.

## Micro-Randomised Trials

`prompts.csv` has one row per decision point, also if nothing was sent:

| Column | Meaning |
|--------|---------|
| `probability` | probability of w = 1 at this decision point |
| `within` | the result: 1 or 0; empty if there was no draw |
| `randomised_at` | when it was drawn; the actual time of the decision point |
| `survey` | the survey of the schedule |
| `survey_sent` | the survey whose link was sent; empty if nothing was sent |
| `status` | `sent`, `withheld` (w = 0 in the mode `send_or_skip`), `missed` or `failed` |

To analyse everybody as randomised, use all rows with a value in `within`, also those with the status `missed` or `failed`. In R:

```r
decisions <- subset(prompts, !is.na(within))
table(decisions$condition, decisions$within)
```

## Working Days

If your surveys use the [[working days of the participants|Configure#weekdays-and-working-days]], `participants.csv` also contains:

| Column | Meaning |
|--------|---------|
| `working_days` | working days the participant chose, e.g. `Mon,Tue,Fri` (always in English) |
| `work_start` | usual start of work, on the participant's clock |

## Problem Reports

If your study uses problem reports, the export contains `problem_reports.csv` with one row per report: number, participant number, time, condition, description, whether there was a screenshot, and the answers of the study team. The descriptions can contain personal data; check them before you share the file. If a text starts with an apostrophe before `=`, `+`, `-` or `@`, the bot added it so that Excel does not run the text as a formula.

## Check Your Data

- **Answers without a prompt** in the merged data usually come from tests or from links that were typed by hand.
- **Several answers with the same prompt ID** mean that one link was used more than once.
- **`status`** tells why a link was not sent: for example `missed` (too late, see `maxSendDelayMinutes`), `failed` (see the column `error`) or `cancelled` (unsubscribed before).

> **NOTE:** Data of a study that was started with release `v2.0.0` or `v3.0.0` have empty cells where the older version did not record anything, and no prompt IDs in the links already sent.
