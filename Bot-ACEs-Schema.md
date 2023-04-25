# Bot Framework SDK Schema

## Methods
### OnSharePointTaskGetCardViewAsync
When the bot-driven ACE is loading on the dashboard in either read mode or edit mode, a call to OnSharePointTaskGetCardViewAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a GetCardViewResponse here. [oh za](#HandleActionResponseType )

<div></div>

#### GetCardViewResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| TemplateType| templateType | CardViewTemplateType | yes, will default to basic card view if not specified | ... |
| AceData| aceData| AceData | no | ... |
| Data | data | ICardParameters | no | ... |
| OnCardSelection | onCardSelection | IOnCardSelectionActionParameters | no | ... |
| CardButtons | cardButtons| ActionButton | no | ... |
| ViewId| viewId | string | yes | id associated with the card view |

#### CardViewTemplateType
| Enum | Value | Description |
| - | - | - |
| BasicCardView | "Basic"
| ImageCardView | "Image"
| PrimaryTextCardView | "PrimaryText"
| SignInCardView | "SignIn"

### OnSharePointTaskGetQuickViewAsync
When the quick view of the bot-driven ACE is loading, a call to OnSharePointTaskGetQuickViewAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a GetQuickViewResponse here.

### OnSharePointTaskGetPropertyPaneConfigurationAsync
When the bot-driven ACE is being edited in edit mode, a call to OnSharePointTaskGetPropertyPaneConfigurationAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a IPropertyPaneConfiguration here.

### OnSharePointTaskSetPropertyPaneConfigurationAsync
When edits to the bot-driven ACE have been made in the property pane and 'apply' has been clicked, a call to OnSharePointTaskSetPropertyPaneConfigurationAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a SetPropertyPaneConfigurationResponse with an option RenderArguments to render a new Card view.

### OnSharePointTaskHandleActionAsync
When a user action emits an Action.Submit or an Action.Execute action, a call to `OnSharePointTaskHandleActionAsync` will be sent to the bot whereby the bot can respond to that user action. The bot should return a HandleActionResponse with an option RenderArguments to render a new view, either Card view or QuickView view.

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