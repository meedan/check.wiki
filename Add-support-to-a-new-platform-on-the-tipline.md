# Add support to a new platform on the tipline

Check Tipline currently integrates with [Zendesk Sunshine Conversations, formerly Smooch](https://smooch.io). So, any platform supported by Smooch can be supported by Check. A few places in different components need to be changed in order to support a new platform.

## Check API

* Add the identifier of the new integration to the constant `SUPPORTED_INTEGRATIONS` in `app/models/bot/smooch.rb`

## Check Web

* Add a new `<SmoochBotIntegrationButton />` component for that integration in `src/app/components/team/SmoochBot/SmoochBotIntegrations.js`