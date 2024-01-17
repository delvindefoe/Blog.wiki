# Trigger Your Lambda Function with DynamoDB Stream

There are multiple ways to trigger or invoke your AWS Lambda function. You can invoke your function directly using

- the AWS [Lambda console](https://docs.aws.amazon.com/lambda/latest/dg/testing-functions.html)
- a function URL HTTP(S) endpoint
- the Lambda API
- an AWS SDK
- the AWS Command Line Interface (AWS CLI)
- AWS toolkits

You can also configure Lambda to read items from a DynamoDB stream and invoke your function to process them. This is what we will focus on in this article.

## Trigger lambda function to process items from DynamoDB stream

Consider the following code snippet.

```TypeScript
    import { DynamoEventSource } from 'aws-cdk-lib/aws-lambda-event-sources';
    import * as dynamodb from 'aws-cdk-lib/aws-dynamodb';
    import * as lambda from 'aws-cdk-lib/aws-lambda';

    // Provision your lambda function and complete its configuration
    declare const lambdaFunction : lambda.Function;

    
    // Provision your DynamoDb table with stream
    const catalogTable = new dynamodb.Table(this, 'CatalogTable', {
        partitionKey: {
            name: 'id',
            type: dynamodb.AttributeType.STRING,
        },
        stream: dynamodb.StreamViewType.NEW_IMAGE,
    });

    // Setup filter criteria for Lambda event filtering
    const filterCriteria = {
        dynamodb: {
            NewImage: {
                // filter criteria to process records with given author
                author: {
                    S: lambda.FilterRule.isEqual('Author One')
                },
                completionDateTime: {
                    N: lambda.FilterRule.notExists()
                } // AND no completion date time
            }
        }
    };

    // Add event source to trigger your function
    lambdaFunction.addEventSource(DynamoEventSource(table, {
        startingPosition: lambda.StartingPosition.TRIM_HORIZON,
        bisectBatchOnError: true,
        batchSize: 100,
        reportBatchItemFailures: true,
        parallelizationFactor: 10,
        filters: [lambda.FilterCriteria.filter(filterCriteria)],
    }));
```

## Resources

- [Lambda event filtering](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventfiltering.html)
- [Lambda FilterRule](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_lambda.FilterRule.html)
- [CDK PR for creating filters](https://github.com/aws/aws-cdk/pull/21917), [diff](https://github.com/aws/aws-cdk/pull/21917/files#diff-cd665ee1585b601e577e691bad83fd1f3f79a3a88a5cc0dce6c8711e178a2313)
- [Tutorial - using filters to process some events](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Streams.Lambda.Tutorial2.html)
- [Invoking Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/lambda-invocation.html)
- [Testing Lambda functions in the console](https://docs.aws.amazon.com/lambda/latest/dg/testing-functions.html)
- [Example tables and data](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/AppendixSampleTables.html)
