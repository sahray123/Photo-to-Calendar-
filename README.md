# Photo-to-Calendar
A Java command-line application that extracts event details from a flyer or poster using OCR and exports confirmed events into a single .ics calendar file.




## The Problem

Students are often bombarded with events shared on flyers, posters and emails. Having to type each event manually into a calendar app is not only tedious, but leaves more room for missed opportunities. The Photo-to-Calendar automates that by extracting the date, times and location directly from images, and letting the user review and fix any OCR mistakes before exporting an .ics file to import into Google Calendar.

The initial MVP plan focused on processing one image at a time and exporting separate .ics files. The final project supports working with multiple images in one session and exporting a single .ics file.


## How It Works  
1. Image input and event name: The user enters a local image path in the terminal. The app checks that the file exists, is not blank and is readable. It allows the user to retry or cancel on errors or have a clean exit (Ctrl+D). The program prompts the user for an event name.
2. Text Extraction: Tess4J uses Tesseract OCR and the bundled English language data to read text from the image.
3. Field Parsing. Regex (Pattern/Matcher) and java.time rules extract the date, start and end times (including automatic 1 hour range for single times and overnight time wrap-arounds).
4. User Review: The user inspects the parsed fields and the system's default time zone, edits fields or presses 'x' to confirm and move on. Invalid date/time formats force the user to retry or cancel; the user cannot confirm and exit with blank fields.
5. Multiple events: After confirming an event, the user can request additional images to be added in the same session. Once finished, iCal4j turns all confirmed events into a single.ics file for manual import into Google Calendar.
   
![System diagram](docs/system-diagram.png)


## Tech Stack 
- Java 17+
- Build Tool: Maven
- Tess4J + Tesseract OCR (eng.traineddata bundled in tessdata/)
- Calendar Generation: iCal4j (to create .ics file)
- Date, Time, Input: java.time(LocalDate, LocalTime, ZonedDateTime, ZoneId) and java.util.Scanner
- Data storing: ArrayList for confirmed events during the session

# Setup & Usage

## Requirements
1. Java 17 or higher
2. Maven (Build Tool)
3. Tesseract OCR (required by Tess4J): run `brew install tesseract` on macOS (or install Tesseract for your system on Windows/Linux - Untested)

## Clone, Build, and Run
1. Clone the repo and enter the project root: `git clone https://github.com/sahray123/Photo-to-Calendar-.git` and `cd Photo-to-Calendar-` (Always run from the repository root. If the program can't find the tessdata/ folder, it will tell the user to run from the repo root and exit the program.)
2. Build: run `mvn package`
3. Run: run `java -jar target/photo-to-calendar-1.0-SNAPSHOT.jar`

### Example Run
```
sahiti@Sahitis-MacBook-Pro photo-to-calendar % java -jar target/photo-to-calendar-1.0-SNAPSHOT.jar

Enter the path to the file containing event information:
/Users/sahiti/Desktop/wkshop.png
Event name: Kubernetes Workshop

1. Event: Kubernetes Workshop
2. Location: WTHR 212
3. Date: October 28, 2026
4. Time: 6:30 — 6:30 P.M.
5. Time Zone: EST

You may now edit. Make sure to fill in empty fields.
Enter 1, 2, 3, 4, 5 or x to confirm and exit: 
x
End time must be different from start time. Back to editing? y/n
y

1. Event: Kubernetes Workshop
2. Location: WTHR 212
3. Date: October 28, 2026
4. Time: 6:30 — 6:30 P.M.
5. Time Zone: EST

Enter 1, 2, 3, 4, 5 or x to confirm and exit: 
4
Time: 6:30-8:30pm

1. Event: Kubernetes Workshop
2. Location: WTHR 212
3. Date: October 28, 2026
4. Time: 6:30 PM - 8:30 PM
5. Time Zone: EST

Enter 1, 2, 3, 4, 5 or x to confirm and exit: 
x
Added "Kubernetes Workshop" (1 event(s) ready).
Would you like to add another image? y/n
n
Event(s) successfully exported to: /Users/sahiti/Downloads/Kubernetes_Workshop.ics
```

## Limitations
1. Tesseract is often unable to accurately read stylized fonts, low-contrast backgrounds or handwritten text. This is the main reason for the manual correction stage.
2. Tesseract must be installed, and the program must be run from the repo root.
3. HEIC and other unsupported formats are rejected (convert to PNG or JPG first).
4. The event title must be typed by the user.
5. Only four US time zones (EST, CST, MST, PST) are accounted for.
6. Past dates are allowed, and the current year is assumed when none is given.
7. A single time becomes a one-hour event.
8. 11-12pm is read as 11pm to noon the next day.
9. The OCR sometimes garbles the order of the text. For example, if it accidentally reads Nov 5 - 7pm, the date can be misread as time.
10. The first match wins for date, time, and location. If the location doesn't include any keywords, there is a chance it does not get read.
11. A file with the same name in Downloads gets overwritten.

## Roadmap 
- [x] Accept local image paths through terminal, with file-existing checks and retry or exit option.
- [x] Extract text from flyer images using Tess4J and bundled tessdata
- [x] Parse event title, date, start/end time, and location with regex and java.time
- [x] Display details with the system default ZoneId and allow interactive editing
- [x] Validate required fields, date/time formats and time zone IDs with clear error messages
- [x] Allow scanning multiple images in one session
- [x] Combine multiple confirmed events into a single .ics export file (using iCal4j)
- [ ] Direct integration with Google Calendar API
- [ ] Graphical user interface with drag and drop images


## Notes 
- Tested manually on macOS across multiple flyer formats, missing fields, invalid date/time formats, and overnight events (did not use automated JUnit Tests)
- Used a separate branch for OCR data fix and added the schedule features directly on the main

      

## Design Documents 
The docs folder contains the project's Eisenhower Matrix and system diagram

## Demo
https://youtu.be/tlyZNWDvfr8








