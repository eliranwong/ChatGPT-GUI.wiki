# Plugins - Input Suggestions

You can customize input suggestions by modifying 'config.inputSuggestions' with use of plugins.

For example:

1. Save a python file, e.g. inputSuggestions.py, in folder "plugins".
2. Add content, for example:

```
import config

config.inputSuggestions = config.inputSuggestions + ["Write a summary", "Write an outline", "Write a letter"]
```
