Simple Tkinter Notepad

This project is a basic notepad application built using Python’s Tkinter library. It allows users to create, open, edit, and save plain text files. The interface is minimal and beginner-friendly.

Features

Open text files: Load existing .txt files into the editor.

Save text files: Save the current contents of the editor to a new or existing file.

Simple GUI: A clean interface built with Tkinter’s Text widget and basic buttons.

Requirements

Python 3.x

Tkinter (usually included by default with Python installations)

How to Run

Make sure Python is installed on your system.

Save the script to a file, for example notepad.py.

Run the script:

python notepad.py


The notepad window will open. You can type text, open existing files, or save new ones.

File Structure

The program contains the following key components:

save_file()
Opens a file dialog and saves the current text to a .txt file.

open_file()
Opens a .txt file and loads its contents into the text area.

Text area (entry)
The main editor where the user types and edits text.

Buttons

“Save file”

“Open file”

Note

This is a minimal notepad example and can be extended with additional features such as cut/copy/paste, search, font customization, or auto-save.
