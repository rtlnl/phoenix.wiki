What do to do to make Phoenix working properly. There are few steps that needs to be taken in order to make everything work.

## Model

First of all, we need to create a **Model**. The model will hold also the data that needs to be served, hence it is important to create it immediately.
To create a model we need to run a **POST** request to the `internal` service, in the following way

```json
POST /management/models
{
  "name": "modelname",
  "signalOrder": ["signal1","signal2"],
  "concatenator": "-"
}
```

After that, you can upload some data. To do so, you can either use the **Streaming** or **Batch** endpoint.

### Data upload in Streaming

You can upload the data in streaming and to do so you can do the following request to the `internal` service.

```json
POST /streaming
{
	"modelName": "modelName",
	"signal": "11",
	"recommendations": [{"item":"1","score":"0.8","type":"article"}]
}
```

These above are simple examples. You can obviously tailor it according to your data.

### Data upload in Batch

If you opt to upload data in batch, you can use either an `S3` location or you can submit multiple rows at the same time. The `S3` example looks like the following

```json
POST /batch
{
    "modelName": "modelName",
    "dataLocation": "s3://bucket/path/data.json"
}
```

If you want to upload data in bulk but row-by-row, you can do the following request

```json
POST /batch
{
    "modelName": "modelName",
    "data": [{"item":"11","score":"0.6","type":"movie"},{"item":"12","score":"0.6","type":"movie"}]
}
```

## Container

After you created a Model, you need to create a container. The container can be created by running a **POST** request in the following way

```json
POST /management/containers
{
  "publicationPoint":"website",
  "campaign":"homepage",
  "models":["modelName"]
}
```

**Note**: before you can create a container, you need to create the model(s).

### Publish

If you want to access your data from the `public` service, you need to make sure that your model is `published`. To do so, you can send a **POST** request in the following manner

```json
POST /management/models/publish
{
  "name":"modelName",
  "signalOrder":["signal1","signal2"],
  "concatenator": "-"
}
```

**Note** that we will change this endpoint in the future. Now your data can be accessible from the `public` service.

### Staging

If you need to modify the data after your model has been `published`, you need to first `stage` it. To do so, run the following request

```json
POST /management/models/staging
{
  "name":"modelName",
  "signalOrder":["signal1","signal2"],
  "concatenator": "-"
}
```

## Recommend

Now that you have a model, data in the model and a container, you can query the `public` endpoint. To access your data you can run the following request

```json
GET /recommend?publicationPoint=website&campaign=homepage&model=modelName&signalId=11
```

and this will return something like the following

```json
{
    "recommendations": [
        {
            "item": "1",
            "score": "0.8",
            "type": "article"
        }
    ]
}
```