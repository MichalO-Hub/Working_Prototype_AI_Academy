IAM Out-of-Process Verification – Local AI Agent

PURPOSE
This agent compares two Excel sheets containing IAM User ID data and produces:
- Delta Excel files
- Locked PDF evidence (after confirmation)
- TXT email templates for notification

FILES
- iam_out_of_process_verification.py  -> Main agent logic
- Run_IAM_Agent.bat                   -> Drag-and-drop launcher
- README.txt                          -> Instructions

USAGE
1. Install Python 3.10+
2. Install dependencies:
   py -m pip install pandas openpyxl reportlab
3. Drag your Excel file onto Run_IAM_Agent.bat
4. Review delta Excel files
5. Type YES to generate PDFs

INPUT REQUIREMENTS
Excel must contain:
Sheet 1: Previous list of User IDs
Sheet 2: Fresh list of User IDs
Columns (case-insensitive):
- Server
- User ID
- User ID owner

GOVERNANCE CONTROLS
- Human-in-the-loop confirmation before evidence generation
- Fail-closed behavior on errors
- Local execution only (no network access)

END
