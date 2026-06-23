### Environment Variables

**All stored in the .env**

`SLACK_BOT_TOKEN` - Authenticates the bot with Slack            
`SLACK_APP_TOKEN` - Enables Slack Socket Mode  
`ALLOWED_CHANNEL_IDS` - Restricts command usage to approved channels  
`FOG_SERVER` - URL of the FOG server  
`FOG_API_TOKEN` - API token used to authenticate requests to FOG  

### Host Lookup 

The `fog_search_host()` function searches FOG for a host that matches the "hostname" given by the user

1. Sends a GET Request to the FOG API (httpx.get)