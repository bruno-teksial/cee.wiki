### Installation
`$ docker-compose up`

### DynamoDB
Création de la base de données `Cee`

Navigateur: `0.0.0.0:8080/shell`


    AWS.config.update({
        region: "us-east-1",
        version: 'latest',
        endpoint: 'http://192.168.65.10:8000',
        accessKeyId: "not-a-real-key",
        secretAccessKey: "not-a-real-secret"
    });

    var dynamodb = new AWS.DynamoDB();

    var params = {
        TableName: 'Cee',
        KeySchema: [
            {
                AttributeName: 'name',
                KeyType: 'HASH',
            },
            {
                AttributeName: 'version', 
                KeyType: 'RANGE', 
            }
        ],
        AttributeDefinitions: [
            {
                AttributeName: 'name',
                AttributeType: 'S',
            },
            {
                AttributeName: 'version',
                AttributeType: 'S',
            },
        ],
        ProvisionedThroughput: {
            ReadCapacityUnits: 1, 
            WriteCapacityUnits: 1, 
        },
    };
    dynamodb.createTable(params, function(err, data) {
        if (err) ppJson(err); // an error occurred
        else ppJson(data); // successful response

    });
