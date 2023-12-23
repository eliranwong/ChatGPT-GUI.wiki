# Setup - Windows

# Download and Setup (Windows)

Run in terminal:

> git clone https://github.com/eliranwong/ChatGPT-GUI.git

> cd ChatGPT-GUI

> python -m venv venv

> .\venv\Scripts\activate

> pip3 install PySide6 openai==0.28.1 tiktoken gtts pyqtdarktheme duckduckgo-search googlesearch-python

Install 'pocketsphinx' to support voice-typing [optional]:

> pip3 install pocketsphinx

Alternatives to PySide6 [optional]:

"ChatGPT-GUI" supports either PySide6, PySide2 or PyQt5.  You may use PySide2 or PyQt5 instead of PySide6, run

> pip3 install qtpy PySide2 PyQt5

In config.py, change "qtLibrary" to either "pyside2" or "pyqt5", e.g.:

> qtLibrary = 'pyside2'

# Run (Windows)

Run in terminal:

> cd ChatGPT-GUI

> .\venv\Scripts\activate

> python ChatGPT-GUI.py