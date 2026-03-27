Random notes as I go along

Course: https://anthropic.skilljar.com/claude-code-in-action

Starts by downloading a project based on node.js that launches a browser where you can describe in words a web element, and have it build the element using react.

## First time setup

First time setting up, run `npm run setup`.  After that, can run `npm run dev` to launch the app.

Some tips and notes:
- Works better for me in WSL vs Windows
- In WSL, need to save to a pure WSL folder, not to One Drive or some other Windows folder that I use a linux symlink to access
- Also need VSCode to be open directly to the folder containing the project files

Another tip: first time in a new project, start claude by running `claude` at the terminal, then run `/init` to help claude wrap its head around the project.  Will result in it producing a **CLAUDE.md** file that gives its summary of what you got goign on. 

We can specify general instructions for Claude, and have these instructions get reflected in the Claude.md file, by starting a prompt with # in Claude terminal.  E.g. can write

`# Use comments sparingly.  Only comment complex code`

Starting a prompt with `#` is known as *memory mode*, and apparently it lets you merge your instructions inot your **CLAUDE.md** file (that is, what you say gets permanently stored into claude's memory rather than being one and done).  In the video, this actually resulted in an update to Claude.md.  For me, did not update the file, woe is me.

Another trick is to mention specific files with the @ symbol. E.g.

```How does the authorization work? @src/components/auth```

This will point claude direclty to the file and save it from having to search through codebase.

This is commonly used to put very common files into memory (into the CLAUDE.md file) so it can more quickly access the important file.  