What is the Snipsfile?

The Snipsfile is a plain text file allowing you to declaratively describe your assistant. It contains a reference to the Snips language models as created in the [Snips Console](https://console.snips.ai), to the skills to add and various settings such as logging info and language.

The Snipsfile is written in [YAML](https://en.wikipedia.org/wiki/YAML) format and supports the following fields:
* `assistant`: The URL of the assistant created in the [console](https://console.snips.ai). To get the URL, just go to the console, select the intent, and copy the URL of the "Download Assistant" yellow button.
* `locale`: The language and country identifiers (RFC 3066) to localise the assistant. (eg. language, calendar representation, measurements units, etc.)
* `logging`: A boolean to activate logging and debugging.
* `default_location`: City and country
* `microphone`: 

## Example Snipsfiles

- Weather assistant
- Home entertainment