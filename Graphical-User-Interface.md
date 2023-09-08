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

* chat or image - this determines whether the message to sent to generate a chat response or an image.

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

# Chat Settings

![chat_settings](https://user-images.githubusercontent.com/25262722/228059589-5d897e87-88bc-4f6b-b95f-59951d931b3f.png)

* OpenAI API Key - enter your OpenAI key

* Organization ID - enter your organization ID; required for ChatGPT-4

* API Model - select 'gpt-3.5-turbo', 'gpt-4' or 'gpt4-32k'

* Max Token - specify maximum token

* Function Calling - enable / disable [function calling](https://github.com/eliranwong/ChatGPT-GUI/wiki/Plugins-%E2%80%90-ChatGPT-Function-Calling)

* Predefined Context - '\[none\]' means do not apply any additional context; '\[custom\]' means apply applying context specified in 'Chat Context' described below; users can add more predefined context via pugins, read more below.

* Chat Context - enter customized context

* Apply Context in - 'First Input Only' or 'All Inputs'

* Latest Online Search Results - check to include; uncheck to exclude

* Maximum Onine Search Results - specify the maximum number of online search results to be included