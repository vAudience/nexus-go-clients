# AIgencyMessage

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**AiModelId** | **string** |  | 
**AiServiceId** | **string** |  | 
**Attachments** | [**AIgencyMessageFileList**](AIgencyMessageFileList.md) | Note: deprecated, but we need to keep it for backward compatibility or do a message data migration | 
**ChannelId** | **string** |  | 
**ChannelName** | **string** |  | 
**ClientMessageId** | Pointer to **string** | ClientMessageID is the caller-supplied idempotency key of the chat-completion request that produced this message, stored verbatim on the user message only — never on the assistant reply. readxs must stay \&quot;*\&quot;: the SSE frame is filtered once with the sender&#39;s access list and then broadcast to every subscriber, so an owner-scoped field would reach some clients but not others. | [optional] 
**Content** | [**AIgencyMessageContentList**](AIgencyMessageContentList.md) |  | 
**ContinuationInstructions** | Pointer to [**ToolContinuationInstructions**](ToolContinuationInstructions.md) |  | [optional] 
**CreatedAt** | **int64** |  | 
**Error** | Pointer to [**AiServiceError**](AiServiceError.md) |  | [optional] 
**ExecutionId** | Pointer to **string** |  | [optional] 
**FeatureUsage** | Pointer to [**[]ExecutionFeatureUsage**](ExecutionFeatureUsage.md) |  | [optional] 
**FinishReason** | Pointer to [**FinishReason**](FinishReason.md) |  | [optional] 
**Id** | **string** |  | 
**MetaData** | Pointer to **map[string]interface{}** |  | [optional] 
**OwnerOrganizationId** | **string** |  | 
**Parameters** | Pointer to [**AIgencyMessageCompletionParameters**](AIgencyMessageCompletionParameters.md) | CompletionParameters is the effective completion configuration that produced this message pair; set on both messages of a pair, nil for messages not created by a chat completion. | [optional] 
**ReferenceId** | Pointer to **string** |  | [optional] 
**RequestInputTokens** | Pointer to **int32** |  | [optional] 
**RequestOutputTokens** | Pointer to **int32** |  | [optional] 
**RequestOverheadTokens** | Pointer to **int32** |  | [optional] 
**ResponseToId** | Pointer to **string** |  | [optional] 
**SenderConversationRole** | [**ConversationRole**](ConversationRole.md) |  | 
**SenderId** | **string** |  | 
**SenderName** | **string** |  | 
**State** | Pointer to **string** |  | [optional] 
**TokenCount** | Pointer to **int32** |  | [optional] 
**TokenDirection** | [**TokenDirection**](TokenDirection.md) |  | 
**Type** | [**AIgencyMessageType**](AIgencyMessageType.md) |  | 
**UpdatedAt** | **int64** |  | 
**UsedCredits** | Pointer to **float64** | UsedCredits is the execution log&#39;s recorded billing amount for this turn (1 credit &#x3D;&#x3D; 1 EUR): its FinalCostInEuro, including multipliers and the minimal-cost floor. The log is recorded even when the budget debit itself fails, so this is what the turn was billed, not proof that the debit succeeded. Set only on the assistant message once tracked (success, cancel, and a filtered turn whose provider reported usage); 0 on the user message and on other error paths. | [optional] 

## Methods

### NewAIgencyMessage

`func NewAIgencyMessage(aiModelId string, aiServiceId string, attachments AIgencyMessageFileList, channelId string, channelName string, content AIgencyMessageContentList, createdAt int64, id string, ownerOrganizationId string, senderConversationRole ConversationRole, senderId string, senderName string, tokenDirection TokenDirection, type_ AIgencyMessageType, updatedAt int64, ) *AIgencyMessage`

NewAIgencyMessage instantiates a new AIgencyMessage object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewAIgencyMessageWithDefaults

`func NewAIgencyMessageWithDefaults() *AIgencyMessage`

NewAIgencyMessageWithDefaults instantiates a new AIgencyMessage object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetAiModelId

`func (o *AIgencyMessage) GetAiModelId() string`

GetAiModelId returns the AiModelId field if non-nil, zero value otherwise.

### GetAiModelIdOk

`func (o *AIgencyMessage) GetAiModelIdOk() (*string, bool)`

GetAiModelIdOk returns a tuple with the AiModelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiModelId

`func (o *AIgencyMessage) SetAiModelId(v string)`

SetAiModelId sets AiModelId field to given value.


### GetAiServiceId

`func (o *AIgencyMessage) GetAiServiceId() string`

GetAiServiceId returns the AiServiceId field if non-nil, zero value otherwise.

### GetAiServiceIdOk

`func (o *AIgencyMessage) GetAiServiceIdOk() (*string, bool)`

GetAiServiceIdOk returns a tuple with the AiServiceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAiServiceId

`func (o *AIgencyMessage) SetAiServiceId(v string)`

SetAiServiceId sets AiServiceId field to given value.


### GetAttachments

`func (o *AIgencyMessage) GetAttachments() AIgencyMessageFileList`

GetAttachments returns the Attachments field if non-nil, zero value otherwise.

### GetAttachmentsOk

`func (o *AIgencyMessage) GetAttachmentsOk() (*AIgencyMessageFileList, bool)`

GetAttachmentsOk returns a tuple with the Attachments field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetAttachments

`func (o *AIgencyMessage) SetAttachments(v AIgencyMessageFileList)`

SetAttachments sets Attachments field to given value.


### GetChannelId

`func (o *AIgencyMessage) GetChannelId() string`

GetChannelId returns the ChannelId field if non-nil, zero value otherwise.

### GetChannelIdOk

`func (o *AIgencyMessage) GetChannelIdOk() (*string, bool)`

GetChannelIdOk returns a tuple with the ChannelId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelId

`func (o *AIgencyMessage) SetChannelId(v string)`

SetChannelId sets ChannelId field to given value.


### GetChannelName

`func (o *AIgencyMessage) GetChannelName() string`

GetChannelName returns the ChannelName field if non-nil, zero value otherwise.

### GetChannelNameOk

`func (o *AIgencyMessage) GetChannelNameOk() (*string, bool)`

GetChannelNameOk returns a tuple with the ChannelName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetChannelName

`func (o *AIgencyMessage) SetChannelName(v string)`

SetChannelName sets ChannelName field to given value.


### GetClientMessageId

`func (o *AIgencyMessage) GetClientMessageId() string`

GetClientMessageId returns the ClientMessageId field if non-nil, zero value otherwise.

### GetClientMessageIdOk

`func (o *AIgencyMessage) GetClientMessageIdOk() (*string, bool)`

GetClientMessageIdOk returns a tuple with the ClientMessageId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetClientMessageId

`func (o *AIgencyMessage) SetClientMessageId(v string)`

SetClientMessageId sets ClientMessageId field to given value.

### HasClientMessageId

`func (o *AIgencyMessage) HasClientMessageId() bool`

HasClientMessageId returns a boolean if a field has been set.

### GetContent

`func (o *AIgencyMessage) GetContent() AIgencyMessageContentList`

GetContent returns the Content field if non-nil, zero value otherwise.

### GetContentOk

`func (o *AIgencyMessage) GetContentOk() (*AIgencyMessageContentList, bool)`

GetContentOk returns a tuple with the Content field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContent

`func (o *AIgencyMessage) SetContent(v AIgencyMessageContentList)`

SetContent sets Content field to given value.


### GetContinuationInstructions

`func (o *AIgencyMessage) GetContinuationInstructions() ToolContinuationInstructions`

GetContinuationInstructions returns the ContinuationInstructions field if non-nil, zero value otherwise.

### GetContinuationInstructionsOk

`func (o *AIgencyMessage) GetContinuationInstructionsOk() (*ToolContinuationInstructions, bool)`

GetContinuationInstructionsOk returns a tuple with the ContinuationInstructions field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetContinuationInstructions

`func (o *AIgencyMessage) SetContinuationInstructions(v ToolContinuationInstructions)`

SetContinuationInstructions sets ContinuationInstructions field to given value.

### HasContinuationInstructions

`func (o *AIgencyMessage) HasContinuationInstructions() bool`

HasContinuationInstructions returns a boolean if a field has been set.

### GetCreatedAt

`func (o *AIgencyMessage) GetCreatedAt() int64`

GetCreatedAt returns the CreatedAt field if non-nil, zero value otherwise.

### GetCreatedAtOk

`func (o *AIgencyMessage) GetCreatedAtOk() (*int64, bool)`

GetCreatedAtOk returns a tuple with the CreatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCreatedAt

`func (o *AIgencyMessage) SetCreatedAt(v int64)`

SetCreatedAt sets CreatedAt field to given value.


### GetError

`func (o *AIgencyMessage) GetError() AiServiceError`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *AIgencyMessage) GetErrorOk() (*AiServiceError, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *AIgencyMessage) SetError(v AiServiceError)`

SetError sets Error field to given value.

### HasError

`func (o *AIgencyMessage) HasError() bool`

HasError returns a boolean if a field has been set.

### GetExecutionId

`func (o *AIgencyMessage) GetExecutionId() string`

GetExecutionId returns the ExecutionId field if non-nil, zero value otherwise.

### GetExecutionIdOk

`func (o *AIgencyMessage) GetExecutionIdOk() (*string, bool)`

GetExecutionIdOk returns a tuple with the ExecutionId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExecutionId

`func (o *AIgencyMessage) SetExecutionId(v string)`

SetExecutionId sets ExecutionId field to given value.

### HasExecutionId

`func (o *AIgencyMessage) HasExecutionId() bool`

HasExecutionId returns a boolean if a field has been set.

### GetFeatureUsage

`func (o *AIgencyMessage) GetFeatureUsage() []ExecutionFeatureUsage`

GetFeatureUsage returns the FeatureUsage field if non-nil, zero value otherwise.

### GetFeatureUsageOk

`func (o *AIgencyMessage) GetFeatureUsageOk() (*[]ExecutionFeatureUsage, bool)`

GetFeatureUsageOk returns a tuple with the FeatureUsage field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFeatureUsage

`func (o *AIgencyMessage) SetFeatureUsage(v []ExecutionFeatureUsage)`

SetFeatureUsage sets FeatureUsage field to given value.

### HasFeatureUsage

`func (o *AIgencyMessage) HasFeatureUsage() bool`

HasFeatureUsage returns a boolean if a field has been set.

### GetFinishReason

`func (o *AIgencyMessage) GetFinishReason() FinishReason`

GetFinishReason returns the FinishReason field if non-nil, zero value otherwise.

### GetFinishReasonOk

`func (o *AIgencyMessage) GetFinishReasonOk() (*FinishReason, bool)`

GetFinishReasonOk returns a tuple with the FinishReason field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFinishReason

`func (o *AIgencyMessage) SetFinishReason(v FinishReason)`

SetFinishReason sets FinishReason field to given value.

### HasFinishReason

`func (o *AIgencyMessage) HasFinishReason() bool`

HasFinishReason returns a boolean if a field has been set.

### GetId

`func (o *AIgencyMessage) GetId() string`

GetId returns the Id field if non-nil, zero value otherwise.

### GetIdOk

`func (o *AIgencyMessage) GetIdOk() (*string, bool)`

GetIdOk returns a tuple with the Id field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetId

`func (o *AIgencyMessage) SetId(v string)`

SetId sets Id field to given value.


### GetMetaData

`func (o *AIgencyMessage) GetMetaData() map[string]interface{}`

GetMetaData returns the MetaData field if non-nil, zero value otherwise.

### GetMetaDataOk

`func (o *AIgencyMessage) GetMetaDataOk() (*map[string]interface{}, bool)`

GetMetaDataOk returns a tuple with the MetaData field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMetaData

`func (o *AIgencyMessage) SetMetaData(v map[string]interface{})`

SetMetaData sets MetaData field to given value.

### HasMetaData

`func (o *AIgencyMessage) HasMetaData() bool`

HasMetaData returns a boolean if a field has been set.

### GetOwnerOrganizationId

`func (o *AIgencyMessage) GetOwnerOrganizationId() string`

GetOwnerOrganizationId returns the OwnerOrganizationId field if non-nil, zero value otherwise.

### GetOwnerOrganizationIdOk

`func (o *AIgencyMessage) GetOwnerOrganizationIdOk() (*string, bool)`

GetOwnerOrganizationIdOk returns a tuple with the OwnerOrganizationId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetOwnerOrganizationId

`func (o *AIgencyMessage) SetOwnerOrganizationId(v string)`

SetOwnerOrganizationId sets OwnerOrganizationId field to given value.


### GetParameters

`func (o *AIgencyMessage) GetParameters() AIgencyMessageCompletionParameters`

GetParameters returns the Parameters field if non-nil, zero value otherwise.

### GetParametersOk

`func (o *AIgencyMessage) GetParametersOk() (*AIgencyMessageCompletionParameters, bool)`

GetParametersOk returns a tuple with the Parameters field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetParameters

`func (o *AIgencyMessage) SetParameters(v AIgencyMessageCompletionParameters)`

SetParameters sets Parameters field to given value.

### HasParameters

`func (o *AIgencyMessage) HasParameters() bool`

HasParameters returns a boolean if a field has been set.

### GetReferenceId

`func (o *AIgencyMessage) GetReferenceId() string`

GetReferenceId returns the ReferenceId field if non-nil, zero value otherwise.

### GetReferenceIdOk

`func (o *AIgencyMessage) GetReferenceIdOk() (*string, bool)`

GetReferenceIdOk returns a tuple with the ReferenceId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetReferenceId

`func (o *AIgencyMessage) SetReferenceId(v string)`

SetReferenceId sets ReferenceId field to given value.

### HasReferenceId

`func (o *AIgencyMessage) HasReferenceId() bool`

HasReferenceId returns a boolean if a field has been set.

### GetRequestInputTokens

`func (o *AIgencyMessage) GetRequestInputTokens() int32`

GetRequestInputTokens returns the RequestInputTokens field if non-nil, zero value otherwise.

### GetRequestInputTokensOk

`func (o *AIgencyMessage) GetRequestInputTokensOk() (*int32, bool)`

GetRequestInputTokensOk returns a tuple with the RequestInputTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestInputTokens

`func (o *AIgencyMessage) SetRequestInputTokens(v int32)`

SetRequestInputTokens sets RequestInputTokens field to given value.

### HasRequestInputTokens

`func (o *AIgencyMessage) HasRequestInputTokens() bool`

HasRequestInputTokens returns a boolean if a field has been set.

### GetRequestOutputTokens

`func (o *AIgencyMessage) GetRequestOutputTokens() int32`

GetRequestOutputTokens returns the RequestOutputTokens field if non-nil, zero value otherwise.

### GetRequestOutputTokensOk

`func (o *AIgencyMessage) GetRequestOutputTokensOk() (*int32, bool)`

GetRequestOutputTokensOk returns a tuple with the RequestOutputTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestOutputTokens

`func (o *AIgencyMessage) SetRequestOutputTokens(v int32)`

SetRequestOutputTokens sets RequestOutputTokens field to given value.

### HasRequestOutputTokens

`func (o *AIgencyMessage) HasRequestOutputTokens() bool`

HasRequestOutputTokens returns a boolean if a field has been set.

### GetRequestOverheadTokens

`func (o *AIgencyMessage) GetRequestOverheadTokens() int32`

GetRequestOverheadTokens returns the RequestOverheadTokens field if non-nil, zero value otherwise.

### GetRequestOverheadTokensOk

`func (o *AIgencyMessage) GetRequestOverheadTokensOk() (*int32, bool)`

GetRequestOverheadTokensOk returns a tuple with the RequestOverheadTokens field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestOverheadTokens

`func (o *AIgencyMessage) SetRequestOverheadTokens(v int32)`

SetRequestOverheadTokens sets RequestOverheadTokens field to given value.

### HasRequestOverheadTokens

`func (o *AIgencyMessage) HasRequestOverheadTokens() bool`

HasRequestOverheadTokens returns a boolean if a field has been set.

### GetResponseToId

`func (o *AIgencyMessage) GetResponseToId() string`

GetResponseToId returns the ResponseToId field if non-nil, zero value otherwise.

### GetResponseToIdOk

`func (o *AIgencyMessage) GetResponseToIdOk() (*string, bool)`

GetResponseToIdOk returns a tuple with the ResponseToId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetResponseToId

`func (o *AIgencyMessage) SetResponseToId(v string)`

SetResponseToId sets ResponseToId field to given value.

### HasResponseToId

`func (o *AIgencyMessage) HasResponseToId() bool`

HasResponseToId returns a boolean if a field has been set.

### GetSenderConversationRole

`func (o *AIgencyMessage) GetSenderConversationRole() ConversationRole`

GetSenderConversationRole returns the SenderConversationRole field if non-nil, zero value otherwise.

### GetSenderConversationRoleOk

`func (o *AIgencyMessage) GetSenderConversationRoleOk() (*ConversationRole, bool)`

GetSenderConversationRoleOk returns a tuple with the SenderConversationRole field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderConversationRole

`func (o *AIgencyMessage) SetSenderConversationRole(v ConversationRole)`

SetSenderConversationRole sets SenderConversationRole field to given value.


### GetSenderId

`func (o *AIgencyMessage) GetSenderId() string`

GetSenderId returns the SenderId field if non-nil, zero value otherwise.

### GetSenderIdOk

`func (o *AIgencyMessage) GetSenderIdOk() (*string, bool)`

GetSenderIdOk returns a tuple with the SenderId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderId

`func (o *AIgencyMessage) SetSenderId(v string)`

SetSenderId sets SenderId field to given value.


### GetSenderName

`func (o *AIgencyMessage) GetSenderName() string`

GetSenderName returns the SenderName field if non-nil, zero value otherwise.

### GetSenderNameOk

`func (o *AIgencyMessage) GetSenderNameOk() (*string, bool)`

GetSenderNameOk returns a tuple with the SenderName field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSenderName

`func (o *AIgencyMessage) SetSenderName(v string)`

SetSenderName sets SenderName field to given value.


### GetState

`func (o *AIgencyMessage) GetState() string`

GetState returns the State field if non-nil, zero value otherwise.

### GetStateOk

`func (o *AIgencyMessage) GetStateOk() (*string, bool)`

GetStateOk returns a tuple with the State field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetState

`func (o *AIgencyMessage) SetState(v string)`

SetState sets State field to given value.

### HasState

`func (o *AIgencyMessage) HasState() bool`

HasState returns a boolean if a field has been set.

### GetTokenCount

`func (o *AIgencyMessage) GetTokenCount() int32`

GetTokenCount returns the TokenCount field if non-nil, zero value otherwise.

### GetTokenCountOk

`func (o *AIgencyMessage) GetTokenCountOk() (*int32, bool)`

GetTokenCountOk returns a tuple with the TokenCount field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenCount

`func (o *AIgencyMessage) SetTokenCount(v int32)`

SetTokenCount sets TokenCount field to given value.

### HasTokenCount

`func (o *AIgencyMessage) HasTokenCount() bool`

HasTokenCount returns a boolean if a field has been set.

### GetTokenDirection

`func (o *AIgencyMessage) GetTokenDirection() TokenDirection`

GetTokenDirection returns the TokenDirection field if non-nil, zero value otherwise.

### GetTokenDirectionOk

`func (o *AIgencyMessage) GetTokenDirectionOk() (*TokenDirection, bool)`

GetTokenDirectionOk returns a tuple with the TokenDirection field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTokenDirection

`func (o *AIgencyMessage) SetTokenDirection(v TokenDirection)`

SetTokenDirection sets TokenDirection field to given value.


### GetType

`func (o *AIgencyMessage) GetType() AIgencyMessageType`

GetType returns the Type field if non-nil, zero value otherwise.

### GetTypeOk

`func (o *AIgencyMessage) GetTypeOk() (*AIgencyMessageType, bool)`

GetTypeOk returns a tuple with the Type field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetType

`func (o *AIgencyMessage) SetType(v AIgencyMessageType)`

SetType sets Type field to given value.


### GetUpdatedAt

`func (o *AIgencyMessage) GetUpdatedAt() int64`

GetUpdatedAt returns the UpdatedAt field if non-nil, zero value otherwise.

### GetUpdatedAtOk

`func (o *AIgencyMessage) GetUpdatedAtOk() (*int64, bool)`

GetUpdatedAtOk returns a tuple with the UpdatedAt field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUpdatedAt

`func (o *AIgencyMessage) SetUpdatedAt(v int64)`

SetUpdatedAt sets UpdatedAt field to given value.


### GetUsedCredits

`func (o *AIgencyMessage) GetUsedCredits() float64`

GetUsedCredits returns the UsedCredits field if non-nil, zero value otherwise.

### GetUsedCreditsOk

`func (o *AIgencyMessage) GetUsedCreditsOk() (*float64, bool)`

GetUsedCreditsOk returns a tuple with the UsedCredits field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetUsedCredits

`func (o *AIgencyMessage) SetUsedCredits(v float64)`

SetUsedCredits sets UsedCredits field to given value.

### HasUsedCredits

`func (o *AIgencyMessage) HasUsedCredits() bool`

HasUsedCredits returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


