# Graphical User Interface

The ChatGPT-GUI Window is separated into left and right areas, by a movable splitter.  Users can move the splitter to either end to hide one of them. 

On the Left, from top to bottom:

* search entry and button for title - enter text here to search for a title, that contains the entered text, in saved record.  You may either press the button or press the "Enter" key after text entry.

* search entry and button for content - enter text here to search for a content, that contains the entered text, in saved record.  You may either press the button or press the "Enter" key after text entry.

* record list - list of saved records or search results.  Select a record to update the content view on the right.

* "Remove" & "Clear All" buttons - remove selected record or remove all records.  Confirmation is required before you proceed the deletion.

* "Help" button - open this wiki page

On the right, from top to bottom:

* message input - users enter a message here to begin or continue a conversation.  The voice checkbox toggle voice-typing.  The send button sends the message.  Alternately, users can press the "Enter" key after text entry.  When a message is sent, a progress bar is displayed to indicate that the message is being processed.

* \+ / - button - toggle multiline user input for message entry

* chat / image / browser / python / system - generate chat response / generate image / send to web browser / execute as a python script / run as a system command

* content view - display conversation content

* Search and Replace - update content with search and replace; "Repace" button replaces selected text only; "ALL" button replaces all strings that matches search input.

* Control interface:

- Settings - open "Chat Settings" dialog, [read more below](https://github.com/eliranwong/ChatGPT-GUI#chat-settings).

- Temperature - according to OpenAI documentation, temperature means "What sampling temperature to use, between 0 and 2. Higher values like 0.8 will make the output more random, while lower values like 0.2 will make it more focused and deterministic."

- Choices - according to OpenAI documentation, choices means "How many chat completion choices to generate for each input message."

- Font - edit the font size of chat record list and content view

- Editable checkbox - toggles to edit the content view or make it read-only

- "New" - open a new conversation

- "Save" saves edited conversation.  Each conservation is automatically saved when a new response is loaded.  Users may edit and updated the content with this button.

Application menu:

* New Database - create a new database file

* Open Database - open an existing database file

* Save Database as - duplicate the currently opened database a different file

* New Chat - create a new chat

* Save Chat - save chat content

* Print Chat - print chat content

* Configure - open settings dialog

* Toggle Dark Theme - toggle between dark and light theme

* Toggle System Tray - toggle system tray; restart the application is required

* Toggle Regular Expression - toggle regular expression for search and replace

* Exit - Exit the application

