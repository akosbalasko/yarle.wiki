![](https://github.com/akosbalasko/yarle/blob/master/screens/yarle-logo.png?raw=true)


Yarle is the ultimate converter tool for you to grab your notes from Evernote and transform into Markdown format.

## Features:

### :bulb: Yarle can convert notes containing:
- :memo: Text
- :link: External links
- :link: Internal links among Evernote notes
- :computer: Codeblocks
- :framed_picture: Inline Images
- :paperclip: Attachments
- :page_facing_up: Webclips

### Works with: 
- :notebook: single enex file (one notebook exported from Evernote)
- :books: or a folder of enex files supported (several notebooks exported and placed into the same folder locally)

### :hammer: Highly customizable: 

- Metadata support: Puts `title`, `creation time`, `update time`, `tags`, and `latlong` `source` meta-information into md as metadata.
- :rocket: Creates Markdown files matching to user-defined templates, see Templates introduced. See [How to use templates with YARLE](Templates.md) for details.
- Updates md files' creation, access, and modification timestamps according to the notes' original create/update/modification time.
- Organizes all attachments into a _resources subfolder (to keep the notes' folder as simple as possible).

## Prerequisite

 - Required [Install Node.js](https://nodejs.org/en/download/) version 10.22.1 or higher.

## No-install execution
Just open a terminal, specify config options in a config file (options detailed in [Configuration](#Configuration)) and type the following:

```javascript
npx -p yarle-evernote-to-md@latest yarle --configFile <path_to_your_file e.g. ./config.json>
```
