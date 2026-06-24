# Environment Variables

**All stored in the .env**

`SLACK_BOT_TOKEN` - Authenticates the bot with Slack            
`SLACK_APP_TOKEN` - Enables Slack Socket Mode  
`ALLOWED_CHANNEL_IDS` - Restricts command usage to approved channels  
`FOG_SERVER` - URL of the FOG server  
`FOG_API_TOKEN` - API token used to authenticate requests to FOG  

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








