This is done through the Check API [Admin UI](https://check-api.checkmedia.org/admin):

- [Create a new API key](https://check-api.checkmedia.org/admin/api_key/new) `/admin/api_key/new`
- Make sure to choose a valid and appropriate expiration date
- Note down the API key
- [Create a new Bot user](https://check-api.checkmedia.org/admin/bot_user/new) `/admin/bot_user/new` associated with the API key object you just created (which is probably the latest one)
- [Create a new Team user](https://check-api.checkmedia.org/admin/team_user/new) `/admin/team_user/new` whose user is the bot user you created above and the team is the one you're giving access to, and choose a proper role (usually `owner` or `editor`)
- Send the API key access token to the team owner, pointing them to the [API documentation](https://github.com/meedan/check-api/blob/develop/doc/api-user.md)

*IMPORTANT: Make sure that the API key you created is associated with the bot user you created, otherwise it will be a global API key with access to all teams.*