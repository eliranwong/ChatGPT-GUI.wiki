# Chat Settings

![latest_setting_dialog](https://github.com/eliranwong/ChatGPT-GUI/assets/25262722/98c93a75-3ca1-445b-8686-fe9f0ded3dae)

* OpenAI API Key - enter your OpenAI key

* Organization ID - enter your organization ID; required for ChatGPT-4

* API Model - select 'gpt-3.5-turbo', 'gpt-3.5-turbo-16k', 'gpt-4' or 'gpt4-32k'

* Max Token - specify maximum token

* Function Calling - enable / disable [function calling](https://github.com/eliranwong/ChatGPT-GUI/wiki/Plugins-%E2%80%90-ChatGPT-Function-Calling)

* Chat with Function Response - if enabled, automatically generated next chat response after a function is called; if disabled, function response is displayed instead

* Predefined Context - '\[none\]' means do not apply any additional context; '\[custom\]' means apply applying context specified in 'Chat Context' described below; users can add more predefined context via pugins, read more below.

* Chat Context - enter customized context; use with selecting '\[custom\]' in 'Predefined Context'

* Apply Context in - 'First Input Only' or 'All Inputs'

* Maximum Onine Search Results - specify the maximum number of online search results to be included; read https://github.com/eliranwong/ChatGPT-GUI/wiki/Integrate-Latest-Internet-Search-Results

* Auto Scroll - enable / disable auto-scrolling as response is displayed as streamed

* Run Python Script Globally - user can run entered text or selected text as a python script; enable this option to run your script in global scope, which allow persistent changes; be careful when you enable this option