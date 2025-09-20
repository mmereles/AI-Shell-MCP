
# AI-Shell-MCP :rocket:


This project create a AI in Python that execute commands on natural language

First Steps:
- install Python UV package and enable venv
``` http
    uv venv
    source .venv/bin/activate 
```
- Install the mcp[cli]
``` http
    uv add "mcp[cli]"
    uv add mcp python-dotenv google-genai
```
- create an Gemini API KEY https://aistudio.google.com/
- paste the API_KEY in a .env file

``` http
    GEMINI_API_KEY=Your_KEY
```
- Run in two consoles, first the terminal-server.py and then the client.py calling the MCP server 

``` http
    python client.py ../../servers/terminal_server/terminal_server.py
```

- Its show up the next image
<img width="862" height="213" alt="image" src="https://github.com/user-attachments/assets/f9a630c6-0341-4f7b-b256-7ff20fa68528" />
