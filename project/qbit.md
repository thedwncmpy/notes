[TOC]

---

# CLI Invoice Audio Log to QuickBooks CSV Study Guide

## Goal

Build a command-line tool that lets you record invoice details by voice and keeps a daily invoice log.

The intended workflow is:

```bash
invoice-log record
```

Then the tool:

1. Starts an audio recording on the spot.

2. Saves the recording with a date-based filename.

3. Creates today's invoice CSV if it does not already exist.

4. Adds a new invoice row to that CSV.

5. Uses a default price of `0`.

6. Stores invoice details such as job details, date, customer name, and customer address.

7. Produces a CSV that can eventually be imported directly into QuickBooks.

## Example Workflow

You run:

```bash
invoice-log record
```

The app records your voice while you say something like:

```
Customer name is Maria Lopez.
Customer address is 123 Main Street, Austin, Texas.
Job details: replaced kitchen faucet and checked water pressure.
```

The app saves an audio file:

```
recordings/06-15-2026/invoice-001.wav
```

Then it creates or updates today's CSV:

```
logs/06-15-2026-invoices.csv
```

With a row like:

```
Date,CustomerName,CustomerAddress,JobDetails,Price,AudioFile
06/15/2026,Maria Lopez,"123 Main Street, Austin, Texas",replaced kitchen faucet and checked water pressure,0,recordings/06-15-2026/invoice-001.wav
```

## Recommended CSV Fields

Start with a simple internal CSV format:

```
Date,CustomerName,CustomerAddress,JobDetails,Price,AudioFile
```

Field meanings:

- `Date`: invoice date, formatted as `MM/DD/YYYY`
- `CustomerName`: customer or client name
- `CustomerAddress`: service address
- `JobDetails`: description of the work performed
- `Price`: default value should be `0`
- `AudioFile`: path to the saved audio recording

This gives you a useful daily record even before transcription or QuickBooks automation is perfect.

## QuickBooks CSV Considerations

QuickBooks imports can be strict, so the safest design is to keep your daily invoice log simple and then add a separate export step later.

Internal daily log:

```
Date,CustomerName,CustomerAddress,JobDetails,Price,AudioFile
06/15/2026,Maria Lopez,"123 Main Street, Austin, Texas",replaced kitchen faucet,0,recordings/06-15-2026/invoice-001.wav
```

QuickBooks export CSV:

```
Customer,Invoice Date,Product/Service,Description,Qty,Rate,Amount,Billing Address
Maria Lopez,06/15/2026,Service,replaced kitchen faucet,1,0,0,"123 Main Street, Austin, Texas"
```

The exact QuickBooks columns may need adjustment depending on whether you import invoices, sales receipts, customers, or transactions. For this project, design the app so QuickBooks-specific formatting lives in an `export-quickbooks` command.

## Roadmap

## 1. Command-Line Basics

Learn how CLI programs receive commands, flags, and arguments.

Concepts:

- Terminal basics
- CLI arguments
- Subcommands like `record`, `list`, `export-quickbooks`
- Exit codes
- Help text

Suggested tools:

- Python: `argparse`, `typer`, or `click`
- Node.js: `commander`
- Go: `cobra`

For this project, Python is probably the easiest starting point.

Example commands:

```bash
invoice-log record
invoice-log list
invoice-log export-quickbooks
```

## 2. Date-Based Daily Logs

The app should create one CSV per day. On the first invoice recording of the day, it should create the file if it does not exist.

Concepts:

- Checking whether a file exists
- Creating folders
- Formatting dates
- Creating CSV headers only once
- Appending rows without overwriting previous invoices

Example daily log path:

```
logs/06-15-2026-invoices.csv
```

Expected behavior:

1. User runs `invoice-log record`.

2. App calculates today's date.

3. App checks whether `logs/06-15-2026-invoices.csv` exists.

4. If it does not exist, app creates it with headers.

5. App appends the new invoice row.

## 3. Audio Recording

Learn how to record audio from your microphone from a CLI app.

Concepts:

- Microphone input
- Audio formats: WAV, MP3, M4A
- Sample rate
- Recording duration
- Starting/stopping recording
- Permissions on macOS

Python libraries to look at:

- `sounddevice`
- `scipy`
- `wave`
- `pyaudio`

Example flow:

```bash
invoice-log record
```

The app records until you press Enter or Ctrl+C.

## 4. Invoice Numbering and Audio Filenames

Each daily recording should have a predictable filename.

Concepts:

- Counting existing invoices for the day
- Creating sequential IDs like `invoice-001`
- Avoiding duplicate filenames
- Keeping audio files organized by date

Example paths:

```
recordings/06-15-2026/invoice-001.wav
recordings/06-15-2026/invoice-002.wav
recordings/06-15-2026/invoice-003.wav
```

## 5. CSV Writing

Your first useful version should append one row per recording.

Concepts:

- CSV headers
- Appending rows
- Escaping commas/quotes
- Keeping data consistent
- Defaulting `Price` to `0`

Minimum row:

```
Date,CustomerName,CustomerAddress,JobDetails,Price,AudioFile
06/15/2026,,,,0,recordings/06-15-2026/invoice-001.wav
```

This means the tool can work even before it understands the recording. You can fill in customer and job details manually at first.

## 6. Transcription and Detail Extraction

After the basic recording and CSV flow works, add transcription.

Concepts:

- Speech-to-text
- Extracting structured fields from spoken text
- Handling missing details
- Reviewing entries before QuickBooks import

Target extracted fields:

- Customer name
- Customer address
- Job details
- Date
- Price, defaulting to `0`

Possible flow:

```bash
invoice-log record
invoice-log transcribe
invoice-log review
invoice-log export-quickbooks
```

Do not start with full automation. Build the reliable manual CSV and audio flow first.

## 7. QuickBooks Export

Treat QuickBooks import as a separate command that converts your daily log into the exact CSV shape QuickBooks expects.

Concepts:

- QuickBooks invoice import requirements
- Customer names
- Billing addresses
- Product/service names
- Invoice dates
- Amounts, rates, and quantities
- Required vs optional fields

Useful command:

```bash
invoice-log export-quickbooks --date 06/15/2026
```

Example output file:

```
exports/06-15-2026-quickbooks-invoices.csv
```

Example QuickBooks-style CSV:

```
Customer,Invoice Date,Product/Service,Description,Qty,Rate,Amount,Billing Address
Maria Lopez,06/15/2026,Service,replaced kitchen faucet,1,0,0,"123 Main Street, Austin, Texas"
```

## 8. Configuration

Eventually you will want reusable settings.

Concepts:

- Config files
- Default recording folder
- Default log folder
- Default export folder
- Default product/service name
- QuickBooks column mappings

Example config:

```toml
logs_dir = "logs"
recordings_dir = "recordings"
exports_dir = "exports"
date_format = "%m/%d/%Y"
default_price = 0
default_product_service = "Service"
```

## 9. Data Validation

Before importing into QuickBooks, validate your invoice data.

Concepts:

- Required fields
- Valid dates
- Known customers
- Valid addresses
- Default price handling
- Missing audio files
- Duplicate invoice rows

Command idea:

```bash
invoice-log validate --date 06/15/2026
```

Validation should catch rows that are missing customer names, job details, or addresses before export.

## 10. Packaging the CLI

Once it works locally, learn how to install it as a command.

Concepts:

- Python packages
- Virtual environments
- `pyproject.toml`
- Console scripts
- Versioning

End goal:

```bash
pip install -e .
invoice-log record
```

## Recommended Build Order

1. Create a CLI with one command: `record`.

2. On `record`, calculate today's date.

3. Create today's CSV log if it does not exist.

4. Add CSV headers when creating the file.

5. Append a row with today's date, blank details, price `0`, and an audio filename.

6. Add real audio recording and save `.wav` files.

7. Add sequential daily audio filenames like `invoice-001.wav`.

8. Add a `list` command to show today's invoices.

9. Add an `edit` or `review` command to fill missing customer/job details.

10. Add transcription after the manual flow works.

11. Add `export-quickbooks`.

12. Package it so you can run it from anywhere.

## Minimum Viable Version

The first version should do only this:

```bash
invoice-log record
```

Output:

```
Recording saved: recordings/06-15-2026/invoice-001.wav
Daily log created: logs/06-15-2026-invoices.csv
Invoice row added with price 0
```

CSV:

```
Date,CustomerName,CustomerAddress,JobDetails,Price,AudioFile
06/15/2026,,,,0,recordings/06-15-2026/invoice-001.wav
```

That gets you a reliable daily invoice log before adding transcription or QuickBooks-specific formatting.
