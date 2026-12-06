# attendance-tracker-python
Live attendance tracker Project Python

Storage: Attendance goes into a CSV file, so there is no database and the data stays after the program closes.
"a" mode: The file opens in append mode, so each day's records are added to the end without erasing old ones.
csv.writer: Writes each record as one row: [date, name, status].
date.today(): Gets today's date, which is stored with every record.
while True loop: Keeps showing the menu until the user picks Exit, which runs break.
try/except FileNotFoundError: Stops the program from crashing if you view records before any exist.
newline="": Prevents blank lines between rows on Windows.
