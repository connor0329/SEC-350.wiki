# Environment Variables

**All stored in the .env**

`SLACK_BOT_TOKEN` - Authenticates the bot with Slack            
`SLACK_APP_TOKEN` - Enables Slack Socket Mode  
`ALLOWED_CHANNEL_IDS` - Restricts command usage to approved channels  
`FOG_SERVER` - URL of the FOG server  
`FOG_API_TOKEN` - API token used to authenticate requests to FOG    
`NINJA_BASE_URL` - URL of NinjaOne API   
`NINJA_CLIENT_ID` - Client ID that authenticates with NinjaOne   
`NINJA_CLEINT_SECRET` - Secret in parallel with Client ID to get an access token   
`NINJA_ALERT_CHANNEL_ID` - Slack channel where the alerts get sent to       

# Internal Organizations

```python
INTERNAL_ORGS = {"Cyber.Local", "Forensics Lab", "Leahy Center"}
```

Stores the organizations the bot will monitor (Only internal orgs)

# Host Lookup 

**The `fog_search_host()` function searches FOG for a host that matches the "hostname" given by the user**

1. Sends a GET Request to the FOG API (`httpx.get`)
2. Authenticates Using the headers in `FOG_HEADERS` (`headers=FOG_HEADERS`)
3. Parses the json dictionary 
4. Returns a list of matching hosts (`return data`)

## Response

```json
[
  {
    "id": 76,
    "name": "lab-pc-01"
  }
]
```

# Deployment

**The `fog_deploy()` function creates a task for a specified host**

1. Initiates a POST that is sent to `/fog/host/<host_id>/task` in a JSON body that has the wanted task type

## Example

```json
{
  "taskTypeID": 10
}
```

# NinjaOne Access Token

1. Send the client ID and secret to NInja
2. Request access using the monitoring scope
3. Parses the json and returns the access token to be used for all calls to the Ninja API

```python
return data ["access_token"]
```

# Ninja Volume Lookup

**The `ninja_volumes()` function pulls disk information from NinjaOne**

```python
r = ninja_client.get(f"{NINJA_BASE_URL}/v2/queries/volumes", headers=headers)
```

Important volume information is returned like:

* Device ID
* Drive letter
* Total capacity
* Free space

Used to calculate the disk space percentages

# Ninja Volume Lookup

The `ninja_device_names` function gets device information 

It creates dictionaries for:

* Device names
* Organization IDs 
* Location IDs
* Offline status

Example:

```python
names[d["id"]] = name
device_orgs[d["id"]] = org
device_locations[d["id"]] = location
device_offline[d["id"]] = offline
```

# Organization and Location Lookup

**These 2 functions convert organization and location IDs into readable names**

```python
def ninja_org_names(token):

def ninja_location_names(token):
```

# Disk Space Check 

**The `check_disk_space()` function checks each of the volumes for low disk space**

The devices get skipped if they are:

* Offline
* Not in an internal organization
* Capacity or free space is missing

If a drive has less than 10% free space it is added to the low disk list and if it recovers above 15% free space it gets added to the recovered list

# Running the Disk Check

**The `run_disk_check` function runs the full NinjaOne disk monitoring process**

1. Gets the Ninja access token
2. Pulls the disk volume
3. Pulls the device names
4. Pulls org names
5. Pulls location names
6. Checks the low or recovered disks lists
7. Sends slack alerts if necessary



# Slash Command Handler

**The `/image` command is made using SlackBolt**

## User Input

When a user types

`/image lab-pc-01`

The handler:

1. Acknowledges the slack request --> `ack()`
2. Takes the hostname typed by the user --> `hostname = command["text"].strip()`
3. Searches FOG for the user given hostname --> `hosts = fog_search_host(hostname)`
4. Checks that a matching host exists
5. Makes a confirmation message
6. Sends the confirmation message back to Slack

## Host Selection

The FOG search will return a list of hosts even if only one matches

Example:

```json
hosts = [
    {
        "id": 76,
        "name": "lab-pc-01"
    }
]
```

The bot will then select the first result: 

```python
host = hosts[0]
```

That makes:

```json
host = {
    "id": 76,
    "name": "lab-pc-01"
}
```

This makes access to properties easy:

```json
host["id"]
host["name"]
```

## Confirmation 

**Before actually creating a deployment task, the bot will ask the user to confirm**

The confirmation message will have

* Hostname
* FOG host ID
* Interactive buttons

Example message:

`Ready to deploy the assigned image to lab-pc-01 (id 76). Confirm?`


# Button Handlers

After the bot sends the confirmation message it then waits for the user to click **Confirm** or **Cancel**

Slack connects each button to a handler using the button's `action_id`

# Confirm Deployment Button

```python
@app.action("deploy_confirm") 
def handle_deploy_confirm(ack, body, respond):
```

This handler runs when the user clicks the Confirm button


***

```python
payload = json.loads(body["actions"][0]["value"])
```

Reads the hidden button value and turns it into a dictionary

The value was created with:

```python
value = json.dumps({"id": host["id"], "name": host["name"]})
```

So after `json.loads()`, the payload is:

```json
{ 
    "id": 76, 
    "name": "lab-pc-01" 
}
```

***

```python
fog_deploy(payload["id"])
```

This queues the deployment task in FOG using the intended host ID. The hostname is not used to queue the task; the host ID is what FOG needs

# Failed Deployment 

If FOG fails to queue the task, the bot replaces the confirmation message with an error  
    
    
This could happen due to:

* Invalid FOG token 
* FOG API issue
* Wrong task type
* Network issue


# Cancel Deployment Button 

```python 
@app.action("deploy_cancel") 
def handle_deploy_cancel(ack, respond):
```

Handler runs when the user interacts with the cancel button

# Main Function

The `main()` function gets the bot ready before it starts listening to Slack

`global FOG_HEADERS` lets the function update the `FOG_HEADERS` dictionary created at the beginning of the file

# FOG User Token Prompt

```python
fog_user_token = getpass.getpass("FOG user token: ").strip()
```

Asks the user to enter the FOG user token when the bot starts (also hides the token while it is being typed or pasted)

* The token is not stored in the `.env` file, which is useful to prevent the bot from automatically starting a deployment after reboot

# FOG Headers

```json
FOG_HEADERS = {
    "fog-api-token": FOG_API_TOKEN,
    "fog-user-token": fog_user_token,
    "Content-Type": "application/json",
}
```

Creates the necessary headers that are used in every FOG API request


# Token Validation

```python
r = httpx.get(f"{FOG_SERVER}/fog/host", headers=FOG_HEADERS, timeout=10)
```

Before the bot actually starts it sends a test request to FOG
    
# Starting the Slack Bot

```python
SocketModeHandler(app, SLACK_APP_TOKEN).start()
```

Once the FOG token is validated, the bot will automatically start listening for Slack events 

`SocketModeHandler` keeps the bot running and allows it receive slash commands, button clicks, and slack interactions


