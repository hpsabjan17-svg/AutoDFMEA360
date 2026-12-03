AUTOMOTIVE FMEA MANAGEMENT SYSTEM — FINAL UPDATED PACKAGE

WINDOWS / VS CODE SETUP
1. Extract this ZIP to a folder, for example D:\FMEA_Automotive_App_FINAL.
2. In VS Code choose File > Open Folder and select the extracted folder.
3. Open Terminal and confirm it is in the folder containing app.py and requirements.txt.
4. Run: py -m venv .venv
5. Run: .\.venv\Scripts\Activate.ps1
6. Run: python -m pip install -r requirements.txt
7. Run: python app.py
8. Open http://127.0.0.1:5000

CHANGES INCLUDED
- Project Details is now the saved-project history page; Edit Details edits only that project.
- + Create New Project opens a separate new-project form and creates a separate project.
- Functional Analysis sibling connector lines use one continuous horizontal line with vertical branches.
- Boundary Diagram is a focused workspace with project selection, box/connect/delete tools and Save.
- Key Characteristics component choices load from the selected project Product Structure; rows can be inserted, edited, deleted and saved.
- Repeated double-clicks on SC points create multiple saved horizontal connections to the last control-point row.
- Function to Product shows entered box numbers and function names, plus component labels/names; double-click cells to toggle X.
- DFMEA SC register displays component, SC point, description/standard, value/tolerance, severity and control-point responsibility.
- Excel export preserves all table rows and includes entered project, product structure, functional analysis, boundary workspace, key characteristics, matrix, SC register, DFMEA, PFMEA, control plan and SC connections.
- Existing styling, colour palette and navigation are retained.

DATABASE / KEEP YOUR LATEST PROJECT HISTORY
The ZIP includes the database file from the uploaded project package. If your current laptop project contains newer work (for example, Project ID 14 or newer SC entries), first copy your existing database\fmea.db into this extracted folder's database folder and replace the included database file. This preserves your latest project history. Keep a backup before doing this. The app will add any missing tables/columns when it starts. The database path is anchored to this app.py folder.
