# TextScrub: Bulk Replace Tool for Text Sanitization


## Overview
TextScrub is a simple text editor designed to aid in redacting text by bulk replacing specified keywords. This tool is particularly useful for preparing text to be pasted into AI chat by removing or replacing sensitive identifiers with more anonymous data. What makes this a little more handy than a regular text editor is that you define a list of key/value pairs for replacement in bulk rather than one word at a time. This list is saved to a json file in your home directory so it's available when you launch the editor again.

I lost some percentage of my eyesight while developing this due to the default white background and black text of the widgets so I added some simple coloring that sort of resembles theming. This editor was 99% done with AI (I _am_ writing some of the README) and one of the first projects I used an LLM for.  It's kind of shocking to come back to this a year later and read the notes about Deepseek and Phind and realize how much has changed in the last year with this technology.

Of note, there is a `textscrub.py` and `textscrub_g.py`. The former is the initial beta using `tkinter`. It's a nice simple library but I thought it would be fun to get the prototype working there and then have AI convert the thign to use GTK.  This is where the latter comes in. It's been quite interesting to see where the various AI models get lost. I was surprised to see how well Phind did, and how miserable DeepSeek is at writing code. But the point is, `textscrub_g.py` is the GTK implementation.

## Features
- **Bulk Replace**: Replace multiple keywords with corresponding values throughout the document.
- **Strip Comments**: Remove every comment from the open file in one go, so you can paste a smaller file into a chat window. Pick Bash, JavaScript, C/C++ or Python. Comment characters inside strings are left alone, and any blank space the comments leave behind gets cleaned up.
- **Themes**: Choose between Default, Solarized Light and Solarized Dark to change how the editor looks.
- **Hotkeys**: Efficiently perform actions using keyboard shortcuts.
- **Preferences**: Save and load preferences, including themes and bulk replace pairs, for a consistent user experience.

## Hotkeys
- **File Menu**
  - New: `Ctrl+N` - Start a new document.
  - Open: `Ctrl+O` - Open an existing document.
  - Save: `Ctrl+S` - Save the current document.
  - Save As: `Ctrl+Shift+S` - Save under a new name.
  - Exit: `Ctrl+Q` - Quit the application.
- **Edit Menu**
  - Undo: `Ctrl+Z` - Undo the last action.
  - Redo: `Ctrl+Y` - Redo the last undone action.
  - Cut: `Ctrl+X` - Cut the selected text.
  - Copy: `Ctrl+C` - Copy the selected text.
  - Paste: `Ctrl+V` - Paste what you copied.
  - Bulk Replace: `Ctrl+B` - Open the dialog where you manage your key/value pairs.
  - Replace: `Ctrl+R` - Run the replacements and highlight what changed. Press it again to swap everything back.
  - Strip Comments: Ask which comment style to remove, then strip those comments from the whole file. It's also in the right-click menu.
  - Theme, Font and Word Wrap are in this menu too.
- **Search Menu**
  - Find: `Ctrl+F` - Search for text in the document.

## Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/blah/textscrub.git
   ```
2. Navigate to the project directory:
   ```bash
   cd textscrub
   ```
3. Install the GTK bits. On Debian or Ubuntu that looks like this:
   ```bash
   sudo apt install python3-gi gir1.2-gtk-3.0 gir1.2-gtksource-4
   ```
4. Run the application:
   ```bash
   ./textscrub_g.py
   ```
   (`./textscrub.py` is the older Tkinter version.)

## Usage
1. **Launch the Application**: Run the script to start the editor.
2. **Set Up Bulk Replace**: Open the bulk replace dialog from the "Edit" menu and add key-value pairs for replacement.
3. **Apply Theme**: Choose a theme from the "Edit" menu to customize the appearance (woah!).
4. **Perform Bulk Replace**: Hit `Ctrl+R` or pick "Replace" from the "Edit" menu to swap the keywords and highlight what changed.
5. **Strip Comments (optional)**: If the file is code, right-click and choose "Strip Comments" (or use the "Edit" menu), then pick the language. Handy when you only want the code itself in the chat.
6. **Shake the AI Sprinkles**: paste the redacted text into whichever probabilistec generative text munging turbo encabulator of your choice and appreciate that your sensitive data hasn't spilled into yet another crevasse of the internet.

## Preferences
TextScrub keeps your theme, font, word wrap setting and bulk replace pairs in `~/.config/textscrub/textscrub-prefs.json`, and loads them again next time you start it. The theme, font and word wrap are saved as soon as you change them. The replace pairs are saved when you click Save in the Bulk Replace dialog.

## Contributing
Contributions are welcome, well, actually just fork it. I have enough merge conflicts at my day job.

## License
This project is licensed under the GNU GPLv3 License. See the LICENSE file for details.
