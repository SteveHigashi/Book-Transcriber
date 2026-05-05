# Book-Transcriber
A way for scholars, book dealers and those that want to commercialize older books that no longer fall under copyrite.
BOOKTRANSCRIBER V1 QUICK START
==============================

FILES INCLUDED
- booktranscriber_v1.html
- phone_transfer_v1.py

RECOMMENDED FOLDER
~/Projects/BookTranscriber/

SUGGESTED STRUCTURE
~/Projects/BookTranscriber/
  incoming/
  projects/
  booktranscriber_v1.html
  phone_transfer_v1.py

STEP 1: MAKE FOLDERS
mkdir -p ~/Projects/BookTranscriber/incoming
mkdir -p ~/Projects/BookTranscriber/projects

STEP 2: MOVE FILES THERE
mv ~/Downloads/booktranscriber_v1.html ~/Projects/BookTranscriber/
mv ~/Downloads/phone_transfer_v1.py ~/Projects/BookTranscriber/

STEP 3: RUN PHONE TRANSFER
python3 ~/Projects/BookTranscriber/phone_transfer_v1.py ~/Projects/BookTranscriber/incoming

STEP 4: OPEN THE HTML APP
Open booktranscriber_v1.html in Chrome.

STEP 5: TEST
- Create a project
- Use Enable Transfer if you need the reminder
- Upload pages from your phone to the Python helper page
- Back in the HTML app, use Import Folder on incoming/
- Auto Rename
- Check Rotation
- Save API key and provider
- Transcribe
- Translate
- Export

NOTES
- Duplicate checking in the Python helper uses SHA-256 and skips duplicates by default.
- Duplicate checking inside the browser app only flags duplicates within the current project.
- Rotation is local only, not AI.
- True physical file renaming on disk is not done by the browser app in V1. The project uses logical names.
