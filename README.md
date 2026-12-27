🛡️ PCCleaner

A simple temporary file cleaner for Windows 10 and 11, written in Python (Tkinter). No extra modules, no Internet connection. Interface in English and French.

Version française

✨ Features
Scan first, then confirm before anything is deleted
User and Windows temporary files
Chrome, Edge and Firefox caches
Crash reports, thumbnails, Downloads, Recycle Bin, custom folder
Keeps recent files (adjustable age)
Refuses sensitive folders, never follows links or junctions
Log you can view and export
📦 Installation
Install Python 3.10 or newer with the Python install manager from https://www.python.org/downloads/ or the Microsoft Store.
Open Command Prompt and run py install 3, then check with py --version.
On GitHub, click Code > Download ZIP and extract it.
Double-click pccleaner.pyw.
🚀 Usage
Select what to clean (close your browsers first).
Click Scan (nothing is deleted).
Click Clean and confirm.

The language follows Windows; use the button at the top right to switch.

🔧 Build an .exe (optional)
py -m pip install pyinstaller
py -m PyInstaller --onefile --noconsole --name PCCleaner pccleaner.pyw

The program is created in dist. It is not signed, so Windows may show a warning.

⚠️ Warning

Files are deleted permanently. Check your choices, especially Downloads and added folders. Provided without any warranty.

📄 License

MIT, see LICENSE.
