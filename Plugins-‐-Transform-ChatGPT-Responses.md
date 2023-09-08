# Plugins - Transform ChatGPT Responses

You can use plugins to process ChatGPT responses before they are displayed.

First, create a python file and save it in folder "plugins".

For example, print response on console in addition to displayint it on GUI:

```
import config

def printOnConsole(text):
    print(text)
    return text

config.chatGPTTransformers.append(printOnConsole)
```

You may even modify the content before it is displayed on the GUI.

In the python file, append the method that transform the response to config.chatGPTTransformers

For example, change all characters to upper cases:

```
import config

def convertToUpperCases(text):
    return text.upper()

config.chatGPTTransformers.append(convertToUpperCases)
```

For example, ChatGPT is weak to produce responses in traditional Chinese.  The following plugin ensure that all simplified Chinese characters are converted into traditional Chinese characters:

```
import config
from opencc import OpenCC

def convertToTraditionalChinese(text):
    cc = OpenCC('s2t')
    return cc.convert(text)

config.chatGPTTransformers.append(convertToTraditionalChinese)
```