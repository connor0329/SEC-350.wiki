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

1. Acknowledges the slack request (`ack()`)
2.  



