# Bot Framework SDK Schema

## Methods
### OnSharePointTaskGetCardViewAsync
When the bot-driven ACE is loading on the dashboard in either read mode or edit mode, a call to `OnSharePointTaskGetCardViewAsync` will be sent to the bot whereby the bot can respond to that user action. The bot should return a [GetCardViewResponse](#GetCardViewResponse) here.


### OnSharePointTaskGetQuickViewAsync
When the quick view of the bot-driven ACE is loading, a call to `OnSharePointTaskGetQuickViewAsync` will be sent to the bot whereby the bot can respond to that user action. The bot should return a [GetQuickViewResponse](#GetQuickViewResponse) here.

### OnSharePointTaskGetPropertyPaneConfigurationAsync
When the bot-driven ACE is being edited in edit mode, a call to `OnSharePointTaskGetPropertyPaneConfigurationAsync` will be sent to the bot whereby the bot can respond to that user action. The bot should return a [GetPropertyPaneConfigurationResponse](#GetPropertyPaneConfigurationResponse) here.

### OnSharePointTaskSetPropertyPaneConfigurationAsync
When edits to the bot-driven ACE have been made in the property pane and 'apply' has been clicked, a call to `OnSharePointTaskSetPropertyPaneConfigurationAsync` will be sent to the bot whereby the bot can respond to that user action. The bot should return a [SetPropertyPaneConfigurationResponse](#SetPropertyPaneConfigurationResponse) with an option RenderArguments to render a new Card view.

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

### BasicCardParameters
extends [BaseCardParameters](#BaseCardParameters) and implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| PrimaryText| primaryText | string | no | primary text displayed in the basic card view |

### ConfirmationDialog
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Title| title| string | yes | title of confirmation dialog |
| Message | message| string | yes | message displayed in confirmation dialog |

### ExecuteAction 
extends [Action](#Action)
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

### GetLocationActionParameters 
implements [ICardParameters](#ICardParameters)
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

### IExecuteCardParameters 
extends [ICardActionParameters](#ICardActionParameters)
| Description | Implemented by
| - | - |
| Key of type string and value of unknown type pair property that can be defined for execute card action parameters. | When passing parameters for Action.Execute, parameters must abide by this interface |

### ImageCardParameters 
extends [BaseCardParameters](#BaseCardParameters) and implements [ICardParameters](#ICardParameters)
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

### ISubmitCardParameters 
extends [ICardActionParameters](#ICardActionParameters)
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

### PrimaryTextCardParameters 
extends [BaseCardParameters](#BaseCardParameters) and implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| PrimaryText| primaryText| string | yes | primary text displayed for a primary text card view |
| Description| description| string | yes | description displayed for a primary text card view |


### PropertyPaneCheckboxProperties 
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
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

### PropertyPaneChoiceGroupProperties 
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Label| label| string | yes | label for the choice group |
| Options| options| [[PropertyPaneChoiceGroupOption](#PropertyPaneChoiceGroupOption)]| yes | array of choice group options for this choice group |

### PropertyPaneDropDownOption 
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Index| index| number| yes | the index for this option |
| Key| key| string | yes | key to uniquely identify this option |
| Text | text | string | yes | text displayed for this option |
| Type| type| PropertyPaneDropDownOption.DropDownOptionType | no, defaults to PropertyPaneDropDownOption.DropDownOptionType.Normal | type of dropdown |

### PropertyPaneDropDownOption.DropDownOptionType
| Enum | Value | Description |
| - | - | - |
| Normal| 0 | render normal menu item
| Divider| 1 | render a divider
| Header| 2 | render menu item as a header

### PropertyPaneDropDownProperties
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| AriaLabel| ariaLabel| string | yes | aria label for the given control|
| AriaPositionInSet| ariaPositionInSet| number | yes | ... |
| AriaSetSize| ariaSetSize| number | yes | ... |
| Label| label| string | yes | label for the choice group |
| Disabled| disabled| boolean | yes | whether the control is enabled |
| ErrorMessage| errorMessage| string | yes | ... |
| SelectedKey| selectedKey| string | yes | key of selected drop down option |
| Options| options| [[PropertyPaneDropDownOption](#PropertyPaneDropDownOption)]| yes | ... |

### PropertyPaneGroup
implements [IPropertyPaneGroupOrConditionalGroup](#IPropertyPaneGroupOrConditionalGroup)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| GroupFields| groupFields| [[PropertyPaneGroupField](#PropertyPaneGroupField)]| yes | array of fields part of this group |
| GroupName| groupName| string | yes | name of the group |
| IsCollapsed| isCollapsed| boolean | yes | whether the group is collapsed in the property pane |
| IsGroupNameHidden| isGroupNameHidden| boolean | yes | whether the group name is hidden|

### PropertyPaneGroupField
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Type| type| [PropertyPaneGroupField.FieldType](#PropertyPaneGroupField.FieldType)| yes | type of property pane group field |
| TargetProperty| targetProperty| string | yes | key of targeted property |
| Properties| properties| [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties) | yes | properties of the group field |
| ShouldFocus| shouldFocus| boolean | yes | whether this control should be focused on|

### PropertyPaneGroupField.FieldType
| Enum | Value 
| - | - | 
| CheckBox| 2 |
| TextField| 3 |
| Toggle| 5|
| Dropdown| 6 |
| Label| 7 |
| Slider| 8 |
| ChoiceGroup| 10 |
| HorizontalRule| 12 |
| Link| 13 |
| DynamicField| 14 |
| DynamicFieldSet| 16 |
| SpinButton| 17 |
| ThumbnailPicker| 18 |
| IconPicker| 19 |

### PropertyPaneLabelProperties
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Text| text| string | yes | text of label property  |
| Required| required| boolean | yes | whether the label is required |

### PropertyPaneLinkPopupWindowProperties
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Width | width| number | yes | width of the popup|
| Height| height| number | yes | height of the popup |
| Title| title| string | yes | title of the popup  |
| PositionWindowPosition| positionWindowPosition| PropertyPaneLinkPopupWindowProperties.PopupWindowPosition | yes | position of popup |

### PropertyPaneLinkPopupWindowProperties.PopupWindowPosition
| Enum | Value 
| - | - | 
| Center | 0|
| RightTop| 1 |
| LeftTop| 2|
| RightBottom| 3 |
| LeftBottom| 4 |

### PropertyPaneLinkProperties
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Text| text| string | yes | text of link property |
| Target | target | string | yes | ...  |
| Href| href| string | yes |...  |
| Disabled| disabled| boolean | yes | whether the control is enabled |
| PopupWindowProps| popupWindowProps| [PropertyPaneLinkPopupWindowProperties](#PropertyPaneLinkPopupWindowProperties)| yes | properties for the popup window |


### PropertyPanePage
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| DisplayGroupsAsAccordion| displayGroupsAsAccordion| boolean | yes | whether the groups on the PropertyPanePage are displayed as accordion or not |
| Groups| groups| [[IPropertyPaneGroupOrConditionalGroup](#IPropertyPaneGroupOrConditionalGroup)]| yes | array of property pane groups belonging on this page |
| Header| header| string | [PropertyPanePageHeader](#PropertyPanePageHeader)| ...  |
| Href| href| string | yes |...  |

| PopupWindowProps| popupWindowProps| [PropertyPaneLinkPopupWindowProperties](#PropertyPaneLinkPopupWindowProperties)| yes | properties for the popup window |

### PropertyPanePageHeader
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Description| description| string| yes | description of the header |

### PropertyPaneSliderProperties
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Label| label| string | yes | label for the slider |
| Value| value| string | yes | value of the slider |
| AriaLabel| ariaLabel| string | yes | aria label for the given control|
| Disabled| disabled| boolean | yes | whether the control is enabled |
| Max| max| number| yes | max value of the slider |
| Min| min| number| yes | min value of the slider |
| Step| step| number| yes | difference between the two adjacent values of the Slider. Defaults to 1 |
| ShowValue| showValue| boolean | yes | whether value of slider is shown |

### PropertyPaneTextFieldProperties
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| Label| label| string | yes | label for the slider |
| Value| value| string | yes | value of the slider |
| AriaLabel| ariaLabel| string | yes | aria label for the given control|
| DeferredValidationTime| deferredValidationTime| number| yes | amount of time to wait before validating after the users stop typing in ms |
| Description| description| string | yes | description displayed for the text field|
| Disabled| disabled| boolean | yes | whether the control is enabled |
| ErrorMessage| errorMessage| string | yes | ... |
| LogName| logName| string | yes | ... |
| MaxLength| maxLength| number| yes | max length of text field|
| Multiline| multiline| boolean | yes | whether or not the text field is a multiline text field |
| Placeholder| placeholder| string | yes | placeholder text for the text field |
| Resizable| resizable| boolean | yes | whether or not the text field is resizable |
| Rows| rows| number| yes | value that specifies the visible height of a text area(multiline text TextField) in lines |
| Underlined| underlined| boolean | yes | whether or not the text field is underlined |
| ValidateOnFocusIn| validateOnFocusIn| boolean | yes | whether to run validation when the PropertyPaneTextField is focused |
| ValidateOnFocusOut| validateOnFocusOut| boolean | yes | whether to run validation when the PropertyPaneTextField is out of focus or on blur|

### PropertyPaneToggleProperties
implements [IPropertyPaneFieldProperties](#IPropertyPaneFieldProperties)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| AriaLabel| ariaLabel| string | yes | aria label for the given control|
| Label| label| string | yes | label for the slider |
| Disabled| disabled| boolean | yes | whether the control is enabled |
| Checked| checked| boolean | yes | whether the toggle is checked |
| Key| key| string | yes | key to uniquely identify the field |
| OffText| offText| string | yes | text to display when toggle is OFF |
| OnText| onText| string | yes | text to display when toggle is ON |
| OnAriaLabel| onAriaLabel| string | yes | text for screen-reader to announce when toggle is ON |
| OffAriaLabel| offAriaLabel| string | yes | text for screen-reader to announce when toggle is OFF |

### QuickViewParameters
implements [ICardActionParameters](#ICardActionParameters), [IOnCardSelectionActionParameters](#IOnCardSelectionActionParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| View| view| string | yes | view id of the desired quick view|

### SelectMediaActionParameters
implements [ICardActionParameters](#ICardActionParameters), [IOnCardSelectionActionParameters](#IOnCardSelectionActionParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| MediaType| mediaType| SelectMediaActionParameters.MediaType | yes | type of media to be selected |
| AllowMultipleCapture| allowMultipleCapture| boolean | yes | whether multiple files can be selected |
| MaxSizePerFile| maxSizePerFile| number| no| max size per file selected|
| SupportedFileFormats| supportedFileFormats| string[] | no | supported file formats of select media action|

### SelectMediaActionParameters.MediaType
| Enum | Value 
| - | - | 
| Image| 1 |
| Audio| 4 |
| Document| 8|

### SelectMediaActionParameters
implements [ICardActionParameters](#ICardActionParameters), [IOnCardSelectionActionParameters](#IOnCardSelectionActionParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| MediaType| mediaType| SelectMediaActionParameters.MediaType | yes | type of media to be selected |
| AllowMultipleCapture| allowMultipleCapture| boolean | yes | whether multiple files can be selected |
| MaxSizePerFile| maxSizePerFile| number| no| max size per file selected|
| SupportedFileFormats| supportedFileFormats| string[] | no | supported file formats of select media action|

### SetPropertyPaneConfigurationResponse
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| ResponseType | responseType | SetPropertyPaneConfigurationResponse.ResponseType | yes | ... |
| RenderArguments | renderArguments | [ISharepointViewResponse](#ISharepointViewResponse)| no | the view you want to render |

### SetPropertyPaneConfigurationResponse.ResponseType
| Enum| Value | Description |
| - | - |-|
| CardView | "Card"| render a card view
| NoOp | "NoOp"| no operation needed

### ShowLocationActionParameters
implements [ICardActionParameters](#ICardActionParameters), [IOnCardSelectionActionParameters](#IOnCardSelectionActionParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| LocationCoordinates| locationCoordinates| [Location](#Location) | yes | location to be shown by show location action |

### SignInCardParameters
extends [BaseCardParameters](#BaseCardParameters) and implements [ICardParameters](#ICardParameters)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| PrimaryText| primaryText | string | yes | primary text displayed in the sign in card view |
| Description| description| string | yes | description displayed in the sign in card view |
| SignInButtonText| signInButtonText| string | yes | text displayed on the sign in button |

### SubmitAction
extends [Action](#Action)
| Property | jsonPropertyName | Type | IsRequired | Description |
| - | - | - | - | - |
| ConfirmationDialog| confirmationDialog| IConfirmationDialog | no | confirmation dialog associated with this action |