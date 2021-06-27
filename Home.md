Welcome to the listmango wiki!

Listmango is a terminal app written in go intended to be a repository for text snippets whether code, musings, lists whatever.

Supports:

1. Converting markdown into something that terminals can display including images and text that represents URLs
1. Uses the neovim api so that editing of notes can use full capabilities of vim/nvim
1. Saves notes to a local sqlite3 database and syncs with a remote postgreql db
1. Supports syntax highlighting 
1. Supports full text searching of notes, titles and keywords (tags) 
1. Compiles and runs code snippets and displays output in a separate scrollable window (currently supports go and c++)
1. Allows entries to be put in **contexts** and **folders** as well as tagged with keywords
1. Links in entry notes can be activated via the keyboard
1. Spell checking is available
