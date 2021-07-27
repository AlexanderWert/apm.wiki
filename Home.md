Field | Example | Description | Potential existing fields | use case
 -- | -- | --  | --  |--
faas.trigger.type | "http" | one of `http`,`pubsub`,`datasource`, `timer`, `other` | |
faas.trigger.request_id | e.g. `123456789` | The iD of the trigger request , message, event, etc. | |
faas.trigger.name | "POST /{proxy+}/Prod" | Human readable name of the trigger instance. | `cloud.source.service.name` |
faas.trigger.id | `arn:aws:sqs:us-east-2:123456789012:my-queue` | The ID of the trigger instance (e.g. Api-ID, SQS-queue-ARN, etc.) | `cloud.source.service.id` |
faas.trigger.version | `2.1` | The version of the trigger.  | `cloud.source.service.version` |
faas.trigger.account.name | "SomeAccount" | The name of the account the trigger belongs to. | `cloud.source.account.name` |
faas.trigger.account.id | `12345678912` | The ID of the account the trigger belongs to. | `cloud.source.account.id` |
faas.trigger.region | `us-east-1` | The cloud region of the trigger. | cloud.region | `cloud.source.region` |
faas.execution | "af9d5aa4-a685-4c5f-a22b-444f80b3cc28" | The execution ID of the current function execution. | | correlation with cloudWatch
faas.coldstart |  true | Boolean value indicating a cold start of a function
faas.name | "my-lambda-function" | the name of the function | use `service.name` for that | 
faas.id | "arn:aws:lambda:us-west-2:123456789012:function:my-lambda-function" | The ID of the function | use `service.id` for this | 
faas.version | "semver:2.0.0" | The version of the function | use `service.version` for this | 
faas.instance | "my-lambda-function:instance-0001" | The instance of the function | use `service.node.name` for this | 



