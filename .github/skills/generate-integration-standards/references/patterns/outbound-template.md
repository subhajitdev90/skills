# Outbound Workflow Template (wf-out-*)

HTTP request trigger → enrich from target system via APIM + reference data → transform → publish to ESB topic.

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
                    "Get_{ENTITY}_from_TargetSystem": {
                        "type": "ApiManagement",
                        "inputs": {
                            "apiManagement": {
                                "operationId": "Get{ENTITY}",
                                "connection": "apiManagementOperation"
                            },
                            "method": "get",
                            "pathTemplate": {
                                "template": "/{entity-api-path}/{id}",
                                "parameters": {
                                    "id": "@triggerBody()?['id']"
                                }
                            }
                        },
                        "runAfter": {}
                    },
                    "Set_BusinessKey": {
                        "type": "SetVariable",
                        "inputs": {
                            "name": "BusinessKeys",
                            "value": {
                                "EntityId": "@{triggerBody()?['id']}",
                                "EntityType": "{ENTITY}"
                            }
                        },
                        "runAfter": {
                            "Get_{ENTITY}_from_TargetSystem": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Transform_using_Data_Mapper_XSLT": {
                        "type": "Xslt",
                        "kind": "DataMapper",
                        "inputs": {
                            "content": "@body('Get_{ENTITY}_from_TargetSystem')",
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
                    "Parse_Transformed_JSON": {
                        "type": "ParseJson",
                        "inputs": {
                            "content": "@body('Transform_using_Data_Mapper_XSLT')",
                            "schema": {}
                        },
                        "runAfter": {
                            "Transform_using_Data_Mapper_XSLT": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Upload_blob_to_storage_container": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "containerName": "@parameters('{ENTITY}ContainerName')",
                                "blobName": "@{guid()}.json",
                                "content": "@body('Parse_Transformed_JSON')",
                                "blobUrl": "@{concat(appsetting('AzureBlob_endpoint'),parameters('{ENTITY}ContainerName'),'/')}"
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "AzureBlob",
                                "operationId": "uploadBlob",
                                "serviceProviderId": "/serviceProviders/AzureBlob"
                            }
                        },
                        "runAfter": {
                            "Parse_Transformed_JSON": [
                                "SUCCEEDED"
                            ]
                        }
                    },
                    "Send_message_to_topic": {
                        "type": "ServiceProvider",
                        "inputs": {
                            "parameters": {
                                "topicName": "@parameters('{ENTITY}TopicName')",
                                "contentData": {
                                    "containerName": "@parameters('{ENTITY}ContainerName')",
                                    "fileName": "@{guid()}.json"
                                },
                                "contentType": "application/json",
                                "userProperties": {
                                    "canonical": "true",
                                    "datatype": "{entitylowercase}",
                                    "status": "new"
                                }
                            },
                            "serviceProviderConfiguration": {
                                "connectionName": "serviceBus",
                                "operationId": "sendMessage",
                                "serviceProviderId": "/serviceProviders/serviceBus"
                            }
                        },
                        "runAfter": {
                            "Upload_blob_to_storage_container": [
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
                            "Send_message_to_topic": [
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
            "Finally_Scope": {
                "type": "Scope",
                "actions": {
                    "Filter_Failed": {
                        "type": "Query",
                        "inputs": {
                            "from": "@result('Try_Scope')",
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
            "When_an_HTTP_request_is_received": {
                "type": "Request",
                "kind": "Http"
            }
        }
    },
    "kind": "Stateful"
}
```

## Placeholders to Replace

| Placeholder | Replace With | Example |
|---|---|---|
| `{ENTITY}` | PascalCase entity name | `CustomerInformation` |
| `{entitylowercase}` | Lowercase entity slug | `customerinformation` |
| `{entity-api-path}` | Target system API path segment | `customers` |
| `Get_{ENTITY}_from_TargetSystem` | GET action name | `Get_CustomerInformation_from_TargetSystem` |
| `ZM{ENTITY}.xslt` | XSLT map filename | `ZMCustomerInformation.xslt` |

## Notes

- Outbound workflows do **not** use Catch_Scope by default (no Service Bus message to dead-letter)
- If enrichment from Azure Tables is needed, add query actions before the transform (see existing outbound workflows for reference data pattern)
- The `userProperties` on the Service Bus message should include `canonical`, `datatype`, and `status`
