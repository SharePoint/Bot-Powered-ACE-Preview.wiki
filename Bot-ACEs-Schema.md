# CSharp Bot Framework SDK

## OnSharePointTaskGetCardViewAsync

## OnSharePointTaskGetQuickViewAsync

## OnSharePointTaskGetPropertyPaneConfigurationAsync

## OnSharePointTaskSetPropertyPaneConfigurationAsync

## OnSharePointTaskHandleActionAsync
When a user action emits an Action.Submit or an Action.Execute action, a call to `OnSharePointTaskHandleActionAsync` will be sent to the bot whereby the bot can respond to that user action. The bot can return a HandleActionResponse with an option RenderArguments to render a new view, either Card view or QuickView view.

### Response: HandleActionResponse
| Property | jsonPropertyName | IsRequired | Description |
| - | - | - | - |
| ResponseType | responseType | yes | ... |
| RenderArguments | renderArguments | no | ... |