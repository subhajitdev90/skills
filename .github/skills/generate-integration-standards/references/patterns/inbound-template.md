# Inbound Workflow Template (wf-in-*)

Service Bus topic subscription trigger → process → write to target system via APIM.

## workflow.json

```json
{
    "definition": {
        "$schema": "https://schema.management.azure.com/providers/Microsoft.Logic/schemas/2016-06-01/workflowdefinition.json#",
        "actions": {
            "Initialize_TerminateResult": {
                "type": "InitializeVariable",
                "inputs": {
                    "variables": [
                        {
                            "name": "TerminateResult",
                            "type": "string",
                            "value": "Failed"
                        }
                    ]
                },
                "runAfter": {}
            },
            "Initialize_BusinessKeys": {
                "type": "InitializeVariable",
                "inputs": {
                    "variables": [
                        {
                            "name": "BusinessKeys",
                            "type": "object",
                            "value": {}
                        }
                    ]
                },
                "runAfter": {
                    "Initialize_TerminateResult": [
                        "SUCCEEDED"
                    ]
                }
            },
            "Try_Scope": {
                "type": "Scope",
                "actions": {
                    "Defer_message_in_a_topic_subscription": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "topicName": "@parameters('{ENTITY}TopicName')",
                                "subscriptionName": "@parameters('{ENTITY}SubscriberName')",
                                "lockToken": "@triggerBody()?['lockToken']",
                                "sessionId": "@triggerBody()?['sessionId']"
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "serviceBus",
                                "operationId": "deferTopicMessageV2",
                                "serviceProviderId": "/serviceProviders/serviceBus"
                            }
                        },
                        "runAfter": {}
                    },
                    "Read_blob_content": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "containerName": "@json(string(triggerBody()?['contentData']))['containerName']",
                                "blobName": "@json(string(triggerBody()?['contentData']))['fileName']"
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "AzureBlob",
                                "operationId": "readBlob",
                                "serviceProviderId": "/serviceProviders/AzureBlob"
                            }
                        },
                        "runAfter": {
                            "Defer_message_in_a_topic_subscription": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Set_BusinessKey": {
                        "type": "SetVariable",
                        "inputs": {
                            "name": "BusinessKeys",
                            "value": {
                                "MessageId": "@{triggerBody()?['messageId']}",
                                "Topic": "@{parameters('{ENTITY}TopicName')}",
                                "Subscription": "@{parameters('{ENTITY}SubscriberName')}"
                            }
                        },
                        "runAfter": {
                            "Read_blob_content": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Transform_using_Data_Mapper_XSLT": {
                        "type": "Xslt",
                        "kind": "DataMapper",
                        "inputs": {
                            "content": "@body('Read_blob_content')?['content']",
                            "map": {
                                "source": "LogicApp",
                                "name": "ZM{ENTITY}.xslt"
                            }
                        },
                        "runAfter": {
                            "Set_BusinessKey": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "For_each_{ENTITY}": {
                        "type": "Foreach",
                        "foreach": "@body('Transform_using_Data_Mapper_XSLT')",
                        "actions": {
                            "__PLACEHOLDER__": "Add entity-specific CRUD logic here"
                        },
                        "runAfter": {
                            "Transform_using_Data_Mapper_XSLT": [
                                "SUCCEEDED"
                            ]
                        },
                        "runtimeConfiguration": {
                            "concurrency": {
                                "repetitions": 1
                            }
                        }
                    },
                    "Get_deferred_message_from_a_topic_subscription": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "topicName": "@parameters('{ENTITY}TopicName')",
                                "subscriptionName": "@parameters('{ENTITY}SubscriberName')",
                                "sequenceNumber": "@triggerBody()?['sequenceNumber']"
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "serviceBus",
                                "operationId": "getDeferredMessageFromTopicV2",
                                "serviceProviderId": "/serviceProviders/serviceBus"
                            }
                        },
                        "runAfter": {
                            "For_each_{ENTITY}": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Complete_the_message_in_a_topic_subscription": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "topicName": "@parameters('{ENTITY}TopicName')",
                                "subscriptionName": "@parameters('{ENTITY}SubscriberName')",
                                "lockToken": "@body('Get_deferred_message_from_a_topic_subscription')?['lockToken']"
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "serviceBus",
                                "operationId": "completeTopicMessageV2",
                                "serviceProviderId": "/serviceProviders/serviceBus"
                            }
                        },
                        "runAfter": {
                            "Get_deferred_message_from_a_topic_subscription": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Set_TerminateResult_-_Succeeded": {
                        "type": "SetVariable",
                        "inputs": {
                            "name": "TerminateResult",
                            "value": "Succeeded"
                        },
                        "runAfter": {
                            "Complete_the_message_in_a_topic_subscription": [
                                "SUCCEEDED"
                            ]
                        }
                    }
                },
                "runAfter": {
                    "Initialize_BusinessKeys": [
                        "SUCCEEDED"
                    ]
                }
            },
            "Catch_Scope": {
                "type": "Scope",
                "actions": {
                    "Dead-letter_the_message_in_a_topic_subscription": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "topicName": "@parameters('{ENTITY}TopicName')",
                                "subscriptionName": "@parameters('{ENTITY}SubscriberName')",
                                "lockToken": "@triggerBody()?['lockToken']"
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "serviceBus",
                                "operationId": "deadLetterTopicMessageV2",
                                "serviceProviderId": "/serviceProviders/serviceBus"
                            }
                        },
                        "runAfter": {}
                    }
                },
                "runAfter": {
                    "Try_Scope": [
                        "FAILED",
                        "SKIPPED",
                        "TIMEDOUT"
                    ]
                }
            },
            "Finally_Scope": {
                "type": "Scope",
                "actions": {
                    "Filter_Failed": {
                        "type": "Query",
                        "inputs": {
                            "from": "@union(result('Try_Scope'),result('Catch_Scope'))",
                            "where": "@equals(item()?['status'], 'Failed')"
                        },
                        "runAfter": {}
                    },
                    "Log_Message_Scope": {
                        "type": "Scope",
                        "actions": {
                            "Compose_and_Parse_LogMessage": {
                                "type": "ParseJson",
                                "inputs": {
                                    "content": {
                                        "azureResource": "@parameters('AzureResourceNameForLogging')",
                                        "businessKeys": [
                                            "@variables('BusinessKeys')"
                                        ],
                                        "context": "@json(string(workflow()))",
                                        "eventId": "@{utcNow()}",
                                        "result": "@body('Filter_Failed')",
                                        "tags": "@json(parameters('{ENTITY}TagsForLogging'))"
                                    },
                                    "schema": {}
                                },
                                "runAfter": {}
                            },
                            "Upload_LogMessage_to_storage_container": {
                                "type": "ServiceProvider",
                                "inputs": {
                                    "parameters": {
                                        "containerName": "@parameters('LogMessageContainerName')",
                                        "blobName": "LogMessage-@{workflow()['run']['name']}.json",
                                        "content": "@body('Compose_and_Parse_LogMessage')",
                                        "blobUrl": "@{concat(appsetting('AzureBlob_endpoint'),parameters('LogMessageContainerName'),'/')}"
                                    },
                                    "serviceProviderConfiguration": {
                                        "connectionName": "AzureBlob",
                                        "operationId": "uploadBlob",
                                        "serviceProviderId": "/serviceProviders/AzureBlob"
                                    }
                                },
                                "runAfter": {
                                    "Compose_and_Parse_LogMessage": [
                                        "SUCCEEDED"
                                    ]
                                }
                            },
                            "Send_message": {
                                "type": "ServiceProvider",
                                "inputs": {
                                    "parameters": {
                                        "queueName": "@parameters('LogMessageQueueName')",
                                        "contentData": {
                                            "containerName": "@parameters('LogMessageContainerName')",
                                            "fileName": "LogMessage-@{workflow()['run']['name']}.json"
                                        },
                                        "contentType": "application/json"
                                    },
                                    "serviceProviderConfiguration": {
                                        "connectionName": "serviceBus",
                                        "operationId": "sendMessage",
                                        "serviceProviderId": "/serviceProviders/serviceBus"
                                    }
                                },
                                "runAfter": {
                                    "Upload_LogMessage_to_storage_container": [
                                        "SUCCEEDED"
                                    ]
                                }
                            }
                        },
                        "runAfter": {
                            "Filter_Failed": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Terminate": {
                        "type": "Terminate",
                        "inputs": {
                            "runStatus": "@variables('TerminateResult')"
                        },
                        "runAfter": {
                            "Log_Message_Scope": [
                                "SUCCEEDED",
                                "TIMEDOUT",
                                "SKIPPED",
                                "FAILED"
                            ]
                        }
                    }
                },
                "runAfter": {
                    "Catch_Scope": [
                        "SUCCEEDED",
                        "TIMEDOUT",
                        "SKIPPED",
                        "FAILED"
                    ],
                    "Try_Scope": [
                        "SUCCEEDED",
                        "TIMEDOUT",
                        "SKIPPED",
                        "FAILED"
                    ]
                }
            }
        },
        "contentVersion": "1.0.0.0",
        "outputs": {},
        "triggers": {
            "When_messages_are_available_in_a_topic_subscription_(peek-lock)": {
                "type": "ServiceProvider",
                "inputs": {
                    "parameters": {
                        "topicName": "@parameters('{ENTITY}TopicName')",
                        "subscriptionName": "@parameters('{ENTITY}SubscriberName')",
                        "maxMessageBatchSize": 5
                    },
                    "serviceProviderConfiguration": {
                        "connectionName": "serviceBus",
                        "operationId": "peekLockTopicMessagesV2",
                        "serviceProviderId": "/serviceProviders/serviceBus"
                    }
                },
                "runtimeConfiguration": {
                    "concurrency": {
                        "runs": 25
                    }
                },
                "splitOn": "@triggerOutputs()?['body']"
            }
        }
    },
    "kind": "Stateful"
}
```

## Placeholders to Replace

| Placeholder | Replace With | Example |
|---|---|---|
| `{ENTITY}` | PascalCase entity name | `SalesPrice` |
| `{entitylowercase}` | Lowercase entity slug (used in folder name) | `salesprice` |
| `For_each_{ENTITY}` | Foreach action name | `For_each_SalesPrice` |
| `ZM{ENTITY}.xslt` | XSLT map filename | `ZMSalesPrice.xslt` |
| `__PLACEHOLDER__` | Entity-specific CRUD actions inside the foreach loop | Check/Create/Update logic |
