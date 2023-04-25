# CSharp Bot Framework SDK

## Methods
### OnSharePointTaskGetCardViewAsync

### OnSharePointTaskGetQuickViewAsync

### OnSharePointTaskGetPropertyPaneConfigurationAsync

### OnSharePointTaskSetPropertyPaneConfigurationAsync

### OnSharePointTaskHandleActionAsync
When a user action emits an Action.Submit or an Action.Execute action, a call to `OnSharePointTaskHandleActionAsync` will be sent to the bot whereby the bot can respond to that user action. The bot can return a HandleActionResponse with an option RenderArguments to render a new view, either Card view or QuickView view.

#### HandleActionResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| ResponseType | responseType | HandleActionResponseType | yes | ... |
| RenderArguments | renderArguments | SharePointViewResponse | no | ... |

#### HandleActionResponseType 
| Enum Value | Description |
| - | - |
| Card |
| QuickView |
| NoOp |