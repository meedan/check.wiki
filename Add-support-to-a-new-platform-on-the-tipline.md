# Add support to a new platform on the tipline

Check Tipline currently integrates with [Zendesk Sunshine Conversations, formerly Smooch](https://smooch.io). So, any platform supported by Smooch can be supported by Check. A few places in different components need to be changed in order to support a new platform.

## Check API

* Add the identifier of the new integration to the constant `SUPPORTED_INTEGRATIONS` in `app/models/bot/smooch.rb`
* Add the logic to get the user external identifier based on the plaform, to method `smooch_user_external_identifier` in `app/models/bot/smooch.rb`
* Add the logic to match a Slack channel to a Smooch user in Check, to method `get_indentifier`, in `app/models/bot/smooch.rb`
* Make sure that the user is able to advertise the tipline in the report visual card, by adding a value to a report setting... this can be done in `config/initializers/report_designer.rb`
* If the service requires a special API endpoint to be called when a message is sent more than 24 hours since the last message from the user, add that logic to `check-api/app/models/concerns/smooch_resend.rb`

## Check Web

* Add a new `<SmoochBotIntegrationButton />` component for that integration in `src/app/components/team/SmoochBot/SmoochBotIntegrations.js`
* Display the icon for requests that come through that integration, in `src/app/components/annotations/TiplineRequest.js`

## Check Slack Bot

* Add the logic to uniquely identify which user a Slack channel refers to, to `index.js`, around line 240