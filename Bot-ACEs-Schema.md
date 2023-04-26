# Bot Framework SDK Schema

## Methods
### OnSharePointTaskGetCardViewAsync
When the bot-driven ACE is loading on the dashboard in either read mode or edit mode, a call to OnSharePointTaskGetCardViewAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a [GetCardViewResponse](#GetCardViewResponse) here.


### OnSharePointTaskGetQuickViewAsync
When the quick view of the bot-driven ACE is loading, a call to OnSharePointTaskGetQuickViewAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a GetQuickViewResponse here.

### OnSharePointTaskGetPropertyPaneConfigurationAsync
When the bot-driven ACE is being edited in edit mode, a call to OnSharePointTaskGetPropertyPaneConfigurationAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a [GetPropertyPaneConfigurationResponse](#GetPropertyPaneConfigurationResponse) here.

### OnSharePointTaskSetPropertyPaneConfigurationAsync
When edits to the bot-driven ACE have been made in the property pane and 'apply' has been clicked, a call to OnSharePointTaskSetPropertyPaneConfigurationAsync will be sent to the bot whereby the bot can respond to that user action. The bot should return a SetPropertyPaneConfigurationResponse with an option RenderArguments to render a new Card view.

### OnSharePointTaskHandleActionAsync
When a user action emits an Action.Submit or an Action.Execute action, a call to `OnSharePointTaskHandleActionAsync` will be sent to the bot whereby the bot can respond to that user action. The bot should return a [HandleActionResponse](#HandleActionResponse) with an option RenderArguments to render a new view, either Card view or QuickView view.

## Schema

### AceData
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| CardSize | cardSize | [AceData.AceCardSize](#AceData.AceCardSize) | yes | Determines whether the card will be a Medium or Large card |
| DataVersion | dataVersion| string | no | ... |
| Id | id | string | yes | the microsoft app id for your bot |
| Title | title| string | yes | Title displayed in bot-driven ACE's header area |
| IconProperty | iconProperty| string| no | ... |
| Description | description| string | yes | Description for bot-driven ACE |
| Properties | properties | any | no (required for SignInCardView) | Property bag for bot-driven ACE<br><br>Requires 'uri' and 'connectionName' properties for Sign In Card View  |

### AceData.AceCardSize
| Enum | Value 
| - | - | 
| Medium| "Medium"
| Large| "Large"

### Action
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Type | type | [Action.ActionType](#Action.ActionType) | yes | Determines the type of action |
| Parameters | parameters | [ICardActionParameters](#ICardActionParameters) | yes | Parameters needed to perform said action |

### Action.ActionType
| Enum | Value | Description |
| - | - | - |
| QuickView | 'QuickView' | this action opens the quick view
| Submit | 'Submit' | action.submit 
| ExternalLink | 'ExternalLink'  |this action opens an external link
| SelectMedia | 'VivaAction.SelectMedia' | this action allows for selecting media for upload
| GetLocation | 'VivaAction.GetLocation' | this action invokes a get location event
| ShowLocation| 'VivaAction.ShowLocation'| this action invokes a show location event
| Execute | 'Execute'| action.execute

### ActionButton
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Title | title | string | yes | text displayed on the button |
| Action | action | [Action](#Action) | yes | action associated with the button |

### BaseCardParameters
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| IconProperty | iconProperty| string | no | ... |
| IconAltText | iconAltText| string | no | ... |
| Title | title | string | no | ... |

### BasicCardParameters extends [BaseCardParameters](#BaseCardParameters) implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| PrimaryText| primaryText | string | no | primary text displayed in the basic card view |

### ExecuteAction extends [Action](#Action)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Verb | verb | string | no | verb associated with this action |

### ExternalLinkParameters
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| IsTeamsDeepLink| isTeamsDeepLink| boolean | no | ... |
| Target| target| string | no | external link to navigate to|

### FocusParameters
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| FocusTarget| focusTarget| string | no | ... |
| AriaLive| ariaLive| FocusParameters.AriaLive | no | ... |

### FocusParameters.AriaLive
| Enum | Value
| - | - | 
| Polite| "polite"
| Assertive| "assertive"
| Off| "off"

### GetCardViewResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| TemplateType| templateType | [GetCardViewResponse.CardViewTemplateType](#GetCardViewResponse.CardViewTemplateType) | yes, will default to basic card view if not specified | Determines whether the card view will be a Basic, Image, Primary Text, or Sign In Card View |
| AceData| aceData| [AceData](#AceData) | no | ... |
| Data | data | [ICardParameters](#ICardParameters) | no | ... |
| OnCardSelection | onCardSelection | [IOnCardSelectionActionParameters](#IOnCardSelectionActionParameters) | no | ... |
| CardButtons | cardButtons| [ActionButton](#ActionButton) | no | ... |
| ViewId| viewId | string | yes | id associated with the card view |

### GetCardViewResponse.CardViewTemplateType
| Enum | Value | Description |
| - | - | - |
| BasicCardView | "Basic"
| ImageCardView | "Image"
| PrimaryTextCardView | "PrimaryText"
| SignInCardView | "SignIn"

### GetLocationActionParameters implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| ChooseLocationOnMap| chooseLocationOnMap| boolean | no, defaults to false | determines whether a location on the map can be chosen |

### GetPropertyPaneConfigurationResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Pages | pages | [[PropertyPanePage](#PropertyPanePage)] | yes | array of page objects in the property pane |
| CurrentPage| currentPage| number | yes | current page displayed in the property pane |
| LoadingIndicatorDelayTime| loadingIndicatorDelayTime| number | no | ... |
| ShowLoadingIndicator| showLoadingIndicator| boolean | no | ... |

### GetQuickViewResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Data| data| [IQuickViewData](#IQuickViewData) | yes | array of page objects in the property pane |
| Template| template| AdaptiveCard | yes | template rendered for the quick view |
| ViewId| viewId| string | yes | id associated with the given quick view |
| Title | title| string | no, title displayed defaults to title property in [AceData](#AceData) | title displayed in the quick view header |
| externalLink | externalLink | [ExternalLinkParameters](#ExternalLinkParameters) | no | ... |
| FocusParameters| focusParameters| [FocusParameters](#FocusParameters) | no | ... |

### HandleActionResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| ResponseType | responseType | HandleActionReponse.ResponseType | yes | ... |
| RenderArguments | renderArguments | [ISharepointViewResponse](#ISharepointViewResponse)| no | the view you want to render |

### HandleActionReponse.ResponseType
| Enum| Value | Description |
| - | - |-|
| CardView | "Card"| render a card view
| QuickView | "QuickView"| render a quick view
| NoOp | "NoOp"| no operation needed

### ICardActionParameters
| Description | Implemented by
| - | - |
| Empty interface implemented by acceptable action parameter classes | [GetLocationActionParameters](#GetLocationActionParameters), [QuickViewParameters](#QuickViewParameters), [SelectMediaActionParameters](#SelectMediaActionParameters), [ShowLocationActionParameters](#ShowLocationActionParameters)|

### ICardParameters
| Description | Implemented by
| - | - |
| Empty interface implemented by acceptable card parameter classes | [BasicCardParameters](#BasicCardParameters), [ImageCardParameters](#ImageCardParameters), [PrimaryTextCardParameters](#PrimaryTextCardParameters), [SignInCardParameters](#SignInCardParameters)|

### IExecuteCardParameters extends [ICardActionParameters](#ICardActionParameters)
| Description | Implemented by
| - | - |
| Key of type string and value of unknown type pair property that can be defined for execute card action parameters. | When passing parameters for Action.Execute, parameters must abide by this interface |

### ImageCardParameters extends [BaseCardParameters](#BaseCardParameters) implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| PrimaryText| primaryText| string | no | primary text to be displayed by the image card view |
| ImageUrl| imageUrl| string | no | url of the image to be displayed by the image card view |
| ImageAltText| imageAltText| string | no | alt text of the image to be displayed by the image card view |

### IOnCardSelectionActionParameters
| Description | Implemented by
| - | - |
| Empty interface implemented by action parameter classes that can be used for the onCardSelection event| [QuickViewParameters](#QuickViewParameters), [SelectMediaActionParameters](#SelectMediaActionParameters), [ShowLocationActionParameters](#ShowLocationActionParameters)|

### IPropertyPaneFieldProperties
| Description | Implemented by
| - | - |
| Empty interface for property pane field properties| [PropertyPaneCheckboxProperties](#PropertyPaneCheckboxProperties), [PropertyPaneChoiceGroupProperties](#PropertyPaneChoiceGroupProperties), [PropertyPaneDropDownProperties](#PropertyPaneDropDownProperties), [PropertyPaneLabelProperties](#PropertyPaneLabelProperties), [PropertyPaneLinkProperties](#PropertyPaneLinkProperties), [PropertyPaneSliderProperties](#PropertyPaneSliderProperties), [PropertyPaneTextFieldProperties](#PropertyPaneTextFieldProperties),[PropertyPaneToggleProperties](#PropertyPaneToggleProperties)|

### IPropertyPaneGroupOrConditionalGroup
| Description | Implemented by
| - | - |
| Empty interface for property pane group or conditional group | [PropertyPaneGroup](#PropertyPaneGroup)|

### IQuickViewData
| Description | Implemented by
| - | - |
| Empty interface for data used to render the quick view | N/A |

### ISharepointViewResponse
| Description | Implemented by
| - | - |
| Empty interface for view response classes | [GetCardViewResponse](#GetCardViewResponse), [GetQuickViewResponse](#GetQuickViewResponse)|

### ISubmitCardParameters extends [ICardActionParameters](#ICardActionParameters)
| Description | Implemented by
| - | - |
| Key of type string and value of unknown type pair property that can be defined for submit card action parameters. | When passing parameters for Action.Submit, parameters must abide by this interface |

### Location
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Latitude| latitude| number | yes | latitude coordinates of location |
| Longitude | longitude| number | yes | longitude coordinates of location  |
| Timestamp| timestamp| number| no | ... |
| Accuracy| accuracy| number| no | ... |

### PrimaryTextCardParameters extends [BaseCardParameters](#BaseCardParameters) implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| PrimaryText| primaryText| string | yes | primary text displayed for a primary text card view |
| Description| description| string | yes | description displayed for a primary text card view |


### PropertyPaneCheckboxProperties implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Text| text| string | yes | text displayed for a checkbox field in the property pane |
| Disabled| disabled| boolean | yes | whether the checkbox is enabled |
| Checked| checked| boolean | yes | whether the checkbox is checked |

### PropertyPaneChoiceGroupIconProperties
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| OfficeFabricIconFontName | officeFabricIconFontName | string | yes | name of the icon to use from the Office Fabric icon set |

### PropertyPaneChoiceGroupImageSize
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Width | width| number | yes | width of the image |
| Height| height| number | yes | height of the image |

### PropertyPaneChoiceGroupOption
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| AriaLabel| ariaLabel| string | yes | aria label for the given control|
| Disabled| disabled| boolean | yes | whether the control is enabled |
| Checked| checked| boolean | yes | whether the control is checked |
| IconProps| iconProps| [PropertyPaneChoiceGroupIconProperties](#PropertyPaneChoiceGroupIconProperties)| yes | properties for the icon associated with the control|
| ImageSize| imageSize| [PropertyPaneChoiceGroupImageSize](#PropertyPaneChoiceGroupImageSize)| yes | size of the image for the control |
| ImageSrc| imageSrc| string| yes | source url for the image of the control |
| Key| key| string| yes | ... |
| Text| text| string| yes | text displayed for the control |