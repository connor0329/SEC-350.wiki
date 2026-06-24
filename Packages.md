# httpx

**Sends HTTP requests to the FOG API, like GET /host/search and POST /host/task**

`httpx.get` - A GET request used to get information from the server

`httpx.post` - A POST request used to send data to the server to create or trigger something

# json

**Used to convert Python data into JSON strings and convert JSON strings back into Python data**

`json.dumps` - converts a Python object  (dictionary or list) into a JSON-formatted string

# os

**lets your program read environment variables**

`os.environ["environment variable"]` - pull values from your .env file after load_dotenv() runs

# sys 

`sys.exit(1)` - Stops the program immediately

# getpass

`getpass.getpass("FOG User Token: ")` - Asks the user to type their FOG user token in the terminal

# load_dotenv

`load_dotenv()` loads variables from your .env file into the environment.

# App

**App comes from Slack Bolt and it makes your Slack bot application**

`app = App(token=SLACK_BOT_TOKEN)` - Creates a Slack app using the bot token

`@app.command("/image")` - Makes the /image slash command

`@app.action("deploy_confirm")` - Connects the Deploy button to the code that handles the click

`@app.action("deploy_cancel")` - Connects the Cancel button 