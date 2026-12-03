# evrowd

My first GitHub repository. 👋

## What is in here

- `index.html` is a small web page that says "Hello Jin Yi".
- `petty-cash.html` is a petty cash tracker. Staff claims go in, and the page adds up the totals.
- `attendance.html` is a staff attendance page. Mark who came to work each day, and it counts the month for you.
- `README.md` is this note. GitHub shows it on the front page of the repository.

## Three words to know

- **Repository**: a folder that lives on GitHub. It keeps your files, and it remembers every change ever made to them.
- **Commit**: one saved change, with a short note saying what changed. Like a save point in a game.
- **Pull request**: a suggested change. Someone proposes it, you look at it, and you press **Merge** to accept it.

## How to see the page

Open `index.html` on GitHub, then press **Raw** or download it and open it in your web browser.

## Petty Cash Tracker

Open `petty-cash.html` in a web browser (on your PC or phone).

1. Type this month's float, for example 1000.
2. Add each claim: date, staff name, category, description and amount in RM.
3. The page shows the total, the cash left, and totals by staff and by category.
4. Press **Download for Excel** to get a file that opens in Excel.
5. Press **Print** to print the month, with lines to sign at the bottom.

The claims are saved in the browser on that device only. Press **Download backup** now and then to keep a copy.

## Staff Attendance

Open `attendance.html` on your phone or PC. It reads the `.dat` file from your fingerprint / face attendance machine.

- **👥 Staff** (first time only): paste your staff, one per line, with the machine number first, for example `7 Ali`. Set the time work starts and your working days.
- **📥 Import**: copy the `.dat` file from the machine with a USB pen drive (often called `attlog.dat`), then press **Choose .dat file**.
  - First punch of the day = time in, last punch = time out. After the start time = **Late**.
  - If a number on the machine has no name yet, the page asks once and remembers.
  - Importing the same file again does not count anything twice. You can **Undo import**.
- **✅ Attendance**: after an import, tap **Not marked** to see who has no punch, then tap each one to set MC, Annual leave or Absent.
  You can also mark people by hand here if the machine is broken.
- **📅 Month**: everyone's attendance % for the month. Tap a name to see their calendar. Press **Excel** for payroll, or **Print** for a full sheet to sign.

When someone leaves the company, use **Mark as left** (not Delete), so their old records stay.
Records are saved on that phone or PC only, so press **Download backup** every week or so.
