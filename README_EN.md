# Learning Azure Functions

<!-- TOC BEGIN -->

- [1. Reference documentation](#p1)
- [1.1. Additional documentation notes](#p1.1.)
- [2. Set of simple functions with HTTP triggers for Azure Functions V4](#p2)
- [2.1. Function createPayment](#p2.1.)
- [2.2. Function deletePayment](#p2.2.)
- [2.3. Function listPayment](#p2.3.)
- [2.4. Function uploadReport](#p2.4.)
- [2.5. Function uploadBlob](#uploadBlob)
- [2.6. Function downloadBlob](#p2.6.)
- [2.7. Function downloadMultyBlob](#p2.7.)
- [3. Set of simple functions with a timer trigger for Azure Functions V4](#p3)
- [4. Set of simple functions with a Blob Storage trigger for Azure Functions V4](#p4)
- [5. Prototype of a distributed application using Blob Storage](#p5)
- [5.1. A brief idea for the application](#p5.1.)
- [5.2. Function with a Blob trigger that publishes an Azure Queue Storage message](#p5.2.)
- [5.3. Azure Queue Storage message consumer function](#p5.3.)
- [5.4. Additional Azure Queue Storage considerations](#p5.4.)
- [6. Working with a local function project](#p6)
- [6.1. Create a function template](#p6.1.)
- [6.2. Create a function](#p6.2.)
- [6.3. Run functions locally](#p6.3.)
- [7. Publishing a local project to the cloud without CI/CD](#p7)
- [7.1. Signing in to Azure](#p7.1.)
- [7.2. Publishing the local az-app01 project to Azure](#p7.2.)
- [7.3. Get the list of deployed functions](#p7.3.)
- [7.4. Stream Function App logs in Azure](#p7.4.)








## My checklist

<body>
Checklist for Azure Functions V4 development

<input disabled="" type="checkbox">The project was created with Azure Functions Core Tools or VS Code.

<input disabled="" type="checkbox">HTTP triggers use app.http(...).

<input disabled="" type="checkbox">To read data from the request body:

<input disabled="" type="checkbox"> JSON: await request.json()

<input disabled="" type="checkbox"> FormData: await request.formData()

<input disabled="" type="checkbox">For query parameters: request.query.get('param')

<input disabled="" type="checkbox">For logging: context.log(), context.error()

<input disabled="" type="checkbox">The response is returned through { status, jsonBody }

<input disabled="" type="checkbox">Local startup and testing are complete (func start)

<input disabled="" type="checkbox">Debug works in VS Code

<input disabled="" type="checkbox">Deploy through the CLI or GitHub Actions

<input disabled="" type="checkbox">Documentation is readily available
</body>


## <a name="p1">1. Reference documentation</a>

- [HTTP Request](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node?tabs=javascript%2Cwindows%2Cazure-cli&pivots=nodejs-model-v4#http-request)

- [Azure Functions Node.js developer guide](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node?tabs=javascript%2Cwindows%2Cazure-cli&pivots=nodejs-model-v4)

Make sure you are reviewing the V4 documentation!

- [Code and test Azure Functions locally](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local?pivots=programming-language-javascript)

- [Azure Functions Core Tools reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference?tabs=v2)

- [Monitor executions in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring#stream-logs)


- [Azure Functions triggers and bindings](https://learn.microsoft.com/en-us/azure/azure-functions/functions-triggers-bindings?tabs=isolated-process%2Cnode-v4%2Cpython-v2&pivots=programming-language-javascript)

- [Azure Functions best practices](https://learn.microsoft.com/en-us/azure/azure-functions/functions-best-practices?tabs=csharp)

- [Azure Functions samples](https://github.com/Azure/azure-functions-nodejs-worker/tree/v4.x/samples)

- [Best practices for secrets in Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/security-concepts#secrets)


- [local.settings.json reference](https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-local?pivots=programming-language-javascript#local-settings-file)


- [Use the Azurite emulator for local Azure Storage development](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite?tabs=visual-studio%2Cblob-storage#use-the-azurite-emulator-for-local-azure-storage-development)

The open-source Azurite emulator lets you create a free local environment for testing Azure Blob, Queue, and Table Storage applications. When the application works locally, you can switch to Azure Storage in the cloud. The emulator runs on Windows, Linux, and macOS.

After installing the libraries, download and install [Azure Storage Explorer](https://azure.microsoft.com/en-us/products/storage/storage-explorer).

**For a local connection:**
- Add connections:
Attach to a local emulator
Trash (Local and Attack) > Local Emulation
You can now see all containers and files in the local Azurite.


**Azure CLI**
Azure CLI container commands do not work with the local emulator. For the emulator, use [Azure Storage Explorer](https://azure.microsoft.com/en-us/products/storage/storage-explorer) or the Storage APIs.

```bash
az storage container list --connection-string ""
```

View blobs in the container:

```bash
az storage blob list --container-name <container-name> --connection-string "UseDevelopmentStorage=true"
```

3. Directly in the file system
Azurite stores data in the folder specified at startup (for example, ./azurite-data).
You can inspect the container and file structure there, but it is not convenient for viewing blob content.

Recommended:
For convenience, Azure Storage Explorer is the best way to work with Azurite Blob Storage locally.


- [Blob trigger for Azure Functions Node.js v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript)

- [Working with blobs](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations?tabs=azure-cli#working-with-blobs)

- [Azure CLI functionapp commands](https://learn.microsoft.com/en-us/cli/azure/functionapp?view=azure-cli-latest)

### <a name="p1.1.">1.1. Additional documentation notes</a>

- Saving secrets:

All secrets (keys and connection strings) should be stored in local.settings.json during local development. This file must not be committed to Git. In production, store secrets in environment variables or Azure Key Vault.

- About CI/CD:

For production deployments, prefer CI/CD (GitHub Actions or Azure DevOps) instead of manual publishing. During development, however, manual publishing is a quick way to deploy functions.

- About Application Information:

For production, it is recommended to enable Application Insights for monitoring and alerts.

- Info update:

Update not only Azure Functions Core Tools regularly, but also the project's npm dependencies.

- Safety:

Do not keep secrets in README, .httpfiles or test scripts - use environment variables.

- About cleanup:

After cloud testing, delete resources that are no longer needed to avoid unnecessary costs.


- About execution environment:

    - Node.js v4 (Isolated Worker Model) -- a modern standard for new projects.
    - For older projects, it could be v3 (Classic Model).

- About setting up a local environment

    - local.settings.json is not deployed to Azure, but it is convenient for storing secrets and connection strings during local development.

    - For cloud secrets, use Azure Key Vault or Application Settings (environment variables).

    - With Node.js V4 (the isolated worker model), you should use **ES Modules**, although many existing examples use the classic syntax. To enable **ES Modules**, add **"type": "module"** to package.json:

```json
    {
      "name": "",
      "version": "1.0.0",
      "description": "",
      "main": "src/functions/*.js",
      "type": "module",   // <------add this line
      "scripts": {
        "start": "func start",
        "test": "echo \"No tests yet...\""
      },
      "dependencies": {....}
    }
```
**Mixing the two JavaScript module syntaxes may cause deployment problems that are not always easy to diagnose.**

- About Project Structure

    - Function code is in functions.

    - host.json — global configuration for the function app.

    - function.json is optional in V4 but may exist for compatibility.

- About working with other triggers

    - In addition to HTTP, Azure Functions support Queue, Timer, Blob, Event Grid, Service Bus, and other triggers.

    - To add a new trigger:

```bash
func new --template "Queue trigger" --name myQueueFunc
```

- About testing:

    - For unit tests, you can use Jest, Mocha, or another test framework.

    - For integration testing, use .http files or curl.
Postman is unnecessarily complex for these examples. It is often easier to use tools that let you inspect the HTTP protocol directly.

- About best practices:

    - Use async/await for asynchronous operations.
    - Handle all errors with try/catch.

    - Do not keep secrets in code.

    - For production monitoring, configure Application Insights.

- About updating tools:

Update Azure Functions Core Tools regularly (npm i -g azure-functions-core-tools@4 --unsafe-perm true).

## <a name="p2">2. Set of simple functions with HTTP triggers for Azure Functions V4</a>

Functions are located in the src/functions directory.

### <a name="p2.1">2.1. Function createPayment</a>

Implements the CRUD create operation.
It accepts payment data as JSON and returns transactionId in the response.
Test scripts are located in the tests directory.
Test script: /tests/test-createPayment.http

Reading the request body asynchronously is the key detail:
```js
    const body = await request.json();
    context.log(`Http body: ${JSON.stringify(body)}`);
```

### <a name="p2.2.">2.2. function deletePayment</a>

Implements the CRUD delete operation.
The function accepts the payment transactionId query parameter and returns HTTP 200.
Test script: /tests/test-deletePayment.http

### <a name="p2.3.">2.3. function listPayment</a>

Implements retrieval of a transaction list.
The function accepts the operating-day date, for example: pdate='2020-11-21'.
It returns an array of transactions.
Test script: /tests/test-listPayments.http

Key implementation details:

- Reading query parameters

```js
    const pdate = request.query.get('pdate'); // Get the operational day date
    context.log(`Query parameter pdate: ${pdate}`);
    if (!pdate){
        throw new Error('Query parameter pdate is required');
    }
```
- Returning HTTP status and JSON

```js
return { status: 200, jsonBody: { paymentList: plist  }};
```

- Error handling

```js
         catch (error) {
            context.error(`Error occured: ${error.message}`);
            return { status: 422, jsonBody: { ok: false, message: error.message }};
        }
```

### <a name="p2.4.">2.4. Function uploadReport</a>

This function uploads and parses multipart/form-data.
You can test it with tests/test-uploadReport.http or with the more complete curl-based script 1-uploadReport.cmd.
The 1-uploadReport.cmd script uploads reportFile.json and saves the response in reportFile.res.

The Azure package methods already provide multipart/form-data parsing, so it is not necessary to use additional libraries such as busboy or multiparty; these libraries do not work in this Node.js V4 setup.

You can read about the properties and methods of the HTTP Request class used here:

```js
    handler: async (request, context) =>
```

[HTTP Request](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node?tabs=javascript%2Cwindows%2Cazure-cli&pivots=nodejs-model-v4#http-request)


### <a name="uploadBlolb">2.5. Function uploadBlob</a>
This example uses a more advanced pattern: integration with Azure Blob Storage. It represents a typical business scenario in which a file is uploaded from a local station and saved in Blob Storage. This task can also be solved in other ways:
- [Using the Azure AzCopy utility](https://github.com/pavlo-shcherbukha/azlearning/blob/tz-000001/azcopy_p.md);
- [Using the @azure/storage-blob package](https://github.com/Azure/azure-sdk-for-js/tree/main/sdk/storage/storage-blob), as in the [Node-RED node for uploading files to Blob Storage](https://github.com/pavlo-shcherbukha/az-blob-strg-node).

For this learning project, developing this function is a building block for more complex distributed applications.

The function code is in [/src/functions/uploadBlob.js](/src/functions/uploadBlob.js). Additional scripts are provided for testing file uploads:

- 2-uploadBlob.cmd - uploads reportFile.json from the current directory;
- 3-uploadBlob.cmd - uploads pic-01.png from ./testimg;
- 4-uploadBlob.cmd - uploads pic-02.png from ./testimg;
- 5-uploadBlob.cmd - uploads pic-03.png from ./testimg;

All files are uploaded as multipart/form-data. You can inspect the result in Azure Storage Explorer: [pic-01](#pic-01). The response has the following JSON structure:

```json

{"ok":true,"message":"File uploaded","fileName":"pic-03.png"}.

```


<kbd><img src="doc/pic-01.png" /></kbd>
<p style="text-align: center;"><a name="pic-01">pic-01</a></p>


### <a name=p2.6.>2.6. function downloadBlob</a>

This function is the reverse of [uploadBlob](#uploadBlob). You can use the Azure CLI utility **AzCopy** to download a file. Here, however, the goal is to build a response that returns binary file content, which is an advanced response pattern.
The function is in [/src/functions/downloadBlob.js](/src/functions/downloadBlob.js). Its purpose is to download a file that was previously uploaded to Blob Storage.

The test script uses curl in [/tests/6-downloadBlob.cmd](/tests/6-downloadBlob.cmd). It does not use the Visual Studio Code HTTP extension because that extension is intended primarily for text responses, while this function returns binary data.

### <a name="p2.7.">2.7. function downloadMultyBlob</a>

This function returns multipart/form-data containing two files and the name of their source container. In other words, the response contains one text field and two files.
The function is in [/src/functions/downloadMultyBlob.js](/src/functions/downloadMultyBlob.js), and the test script is in [/tests/6-downloadMultyBlob.cmd](/tests/6-downloadMultyBlob.cmd).

## <a name="p3">3. Set of simple functions with a timer trigger for Azure Functions V4</a>

This example includes only one function. Timer-triggered functions run continuously and may add to hosting costs, so they should be used carefully. In many scenarios, it is better to use Blob Storage change triggers or a Blob Queue trigger.

The function is in [/src/functions/timerWriteLog.js](/src/functions/timerWriteLog.js). The schedule can be written directly in code:

```js
const { app } = require('@azure/functions');

app.timer('timerFunc', {
    schedule: '0 */1 * * * *', // every 1 minute
    handler: async (myTimer, context) => {
        context.log('Timer function executed at:', new Date().toISOString());
    }
});
```
or loaded from an environment variable:

```json
// local.settings.json
{
  "IsEncrypted": false,
  "Values": {
    "TIMER_SCHEDULE": "0 */1 * * * *"
  }
}
```

```js
const { app } = require('@azure/functions');

app.timer('timerFunc', {
    //schedule: '0 */1 * * * *', // every 1 minute
    schedule: process.env.TIMER_SCHEDULE
    handler: async (myTimer, context) => {
        context.log('Timer function executed at:', new Date().toISOString());
    }
});

```

In addition, all [timer trigger configuration options](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-timer?tabs=python-v2%2Cisolated-process%2Cnodejs-v4&pivots=programming-language-javascript#configuration) can be written in code:


```js

app.timer('timerFunc', {
    schedule: process.env.TIMER_SCHEDULE, // or as a literal string
    runOnStartup: true,
    useMonitor: false,
    handler: async (myTimer, context) => { ... }
});
```

Timer-triggered functions work reliably with the local emulator on Windows.



## <a name="p4">4. Set of simple functions with a Blob Storage trigger for Azure Functions V4</a>

**Blob Storage triggers** invoke a function when a file is added or modified in a Blob Storage container. They are useful for processing uploaded files, generating thumbnails, parsing documents, and similar tasks.

**Documentation:**
[Blob trigger for Azure Functions Node.js v4](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-blob-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript)

[Tutorial: Trigger Azure Functions on blob containers using an event subscription](https://learn.microsoft.com/en-us/azure/azure-functions/functions-event-grid-blob-trigger?pivots=programming-language-javascript)


[Working with blobs](https://learn.microsoft.com/en-us/azure/azure-functions/storage-considerations?tabs=azure-cli#working-with-blobs)


The following steps are used to develop the function:

- Stop any existing Azurite process, then start Azurite:

```bash
azurite --location ./azurite-data --debug ./azurite-debug.log
```

- Use Azure Storage Explorer to create a Blob container:
Open Storage Explorer → Local & Attached → Local Emulator → Blob Containers → New Blob Container → test-blob-events

- Create the **blobEventHandler** function and implement its code (Azure Functions V4):

The function code is in [/src/functions/blobEventHandler.js](/src/functions/blobEventHandler.js). This example configures a Blob trigger. Documentation may differ when moving from V3 to V4, so pay close attention to the V4 binding syntax. Create the local container named "test-blob-events" in Azurite. Uploading or modifying files in that container triggers this function, so it can then parse a file or perform processing such as video analysis.


## <a name="p5">5. Prototype of a distributed application using Blob Storage</a>

### <a p5.1.>5.1. A brief idea for the application</a>

Plugin architecture is shown on the chart. The diagram describes this arthropods.

```mermaid
graph TD
    azblob_pages["Static Page"] -- "HTTP GET" --> appwebpages["page to load files"]
    appwebpages -- "HTTP POST" --> azf_uploadfile["Loading file"]
    azf_uploadfile -- "az BlobStore API" --> azblob-ifiles["Files on Blob Stage"]
    az_on_uploadTrigget["Azure Blob Storage trigger"] --"On add or update, publish a queue message" --> InputQueue["Queue for new-file messages"]
    InputQueue -- "Read queue message" --> azf_fileProcessor["File processor"]
    azf_fileProcessor -- "Write processed file to another Blob Storage container" --> azf_processed_files["Processed files"]
```

Description of each component and stream:

    azblob_pages["Static Page"]: The starting point is a static website hosted in Azure Blob Storage and used as the user interface.

    -- "HTTP GET" --> appwebpages["File upload page"]: The user opens the file-upload page that is served by the static website.

    appwebpages -- "HTTP POST" --> azf_uploadfile["Upload file"]: This is the key step. The user submits an HTTP POST request from the upload page to the Azure Function azf_uploadfile. The request contains multipart/form-data with the file.

    azf_uploadfile -- "Azure Blob Storage API" --> azblob-ifiles["Files in Blob Storage"]: After receiving the file, azf_uploadfile uses the Azure Blob Storage API (through @azure/storage-blob) to save it in the azblob-ifiles container.

    az_on_uploadTrigger["Azure Blob Storage trigger"]: This Azure Function has a Blob trigger. It runs automatically when a new file is added or an existing file is updated in the azblob-ifiles container.

    -- "Publish a message on add or update" --> InputQueue["New-file message queue"]: When the Blob trigger runs, instead of processing the file directly, it publishes a message to InputQueue. This is a common distributed-app pattern because it decouples the upload function from potentially long-running processing.

    InputQueue -- "Read a queue message" --> azf_fileProcessor["File processor"]: This is an Azure Queue trigger function. It listens to InputQueue and runs whenever a new message appears (for example, a message containing the link to the newly uploaded file). It performs the main file-processing logic.

    azf_fileProcessor -- "Write the processed file to another Blob Storage container" --> azf_processed_files: After processing, azf_fileProcessor stores the result in another Blob Storage container named azf_processed_files. This separates incoming and processed data.

### <a name="p5.2.">5.2. Function with a Blob trigger that publishes an Azure Queue Storage message</a>

The function itself is in [/src/functions/appBlobHandler.js](/src/functions/appBlobHandler.js).

**Code details:**

- The first issue is publishing a message to a queue. In Node.js V4, this is implemented with an output binding. See [Azure Queue storage output bindings for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-output?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript) for a working description and examples.

    First, queueOutput must be declared before the trigger function.

    ```js
        import "@azure/functions-extensions-blob";
        import { app, output } from "@azure/functions"; // Added 'output'
        import { BlobServiceClient } from "@azure/storage-blob";


        const queueOutput = output.storageQueue({
            queueName: 'blob-processing-queue',
            connection: 'AzureWebJobsStorage',
        });

        app.storageBlob("appBlobHandler", {...})

    ```

- Pass queueOutput to the trigger function through extraOutputs:

    ```js
    app.storageBlob("appBlobHandler", {
        path: 'app-container/{name}', // Make sure this is your container
        connection: 'AzureWebJobsStorage',
        extraOutputs: [queueOutput],
        handler: async (blobContent, context) => {
            context.log(`Blob trigger processing: ${context.triggerMetadata.name}`);

            const blobName = context.triggerMetadata.name;
            const containerName = "app-container"; // Corrected: match the trigger path
            ......
    });       
    ```

- Publishing a message is simple inside the **handler**: handler: async (blobContent, context) => { ... }.


    ```js
            const queueData = {
                    blobName: blobName,
                    containerName: containerName,
                    blobSize: blobProperties.contentLength,
                    contentType: blobProperties.contentType,
                    uploadedAt: new Date().toISOString(),
                    blobUrl: blobClient.url
                };
            context.extraOutputs.set( queueOutput, queueData);
            context.log(`Message sent to blob-processing-queue: ${JSON.stringify(queueData)}`);                

    ```

For details about **inputs** and **outputs**, see [Inputs and outputs](https://learn.microsoft.com/en-us/azure/azure-functions/functions-reference-node?tabs=javascript%2Cwindows%2Cazure-cli&pivots=nodejs-model-v4#inputs-and-outputs). Input and output bindings are separate from the code you write inside the function handler.

When we upload a blob to the **"app-container"** container, the result is shown in [pic-02](#pic-02).

<kbd><img src="doc/pic-02.png" /></kbd>
<p style="text-align: center;"><a name="pic-02">pic-02</a></p>


The configured trigger reads properties of the saved blob and sends a message to the queue. You can see that message in [pic-03](#pic-03).

<kbd><img src="doc/pic-03.png" /></kbd>
<p style="text-align: center;"><a name="pic-03">pic-03</a></p>

The purpose of this exercise is not to move the entire blob object through the queue, but to pass a small JSON message containing the properties needed to process the blob.
The next step is to read messages from the queue and process the blob referenced by each message. This requires designing a queue consumer function.

### <a name="p5.3.">5.3. Azure Queue Storage message consumer function</a>

The function reads messages from **blob-processing-queue**. It locates and reads the referenced blob, then copies it to another container. It then publishes a message to **blob-copy-response-queue**: the success response is shown in [pic-05](#pic-05), and an error response is shown in [pic-04](#pic-04).

<kbd><img src="doc/pic-04.png" /></kbd>
<p style="text-align: center;"><a name="pic-04">pic-04</a></p>


<kbd><img src="doc/pic-05.png" /></kbd>
<p style="text-align: center;"><a name="pic-05">pic-05</a></p>



Key points for this function:

- The response queue output binding is declared in the same way as the previous example:

```js
    import "@azure/functions-extensions-blob";
    import { app, output, input } from "@azure/functions"; // Added 'input' and 'output'
    import { BlobServiceClient } from "@azure/storage-blob";

    // Declare the responseQueueOutput binding outside the function
    const responseQueueOutput = output.storageQueue({
        name: "responseQueueMessage",
        queueName: "blob-copy-response-queue",
        connection: "AzureWebJobsStorage"
    });
```

- Queue trigger declaration
Documentation for this trigger type is available in [Azure Queue storage trigger for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript). The [Usage](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript#usage) section explains that if the queue payload is JSON, it is automatically deserialized into an object.

```text
Access the queue item as the first argument to your function. If the payload is JSON, the value is deserialized into an object.
```
The [Metadata](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript#message-metadata) section lists the available message properties. Queue metadata does not include a Content-Type property, so the application must determine the blob content type itself or retrieve it from the blob properties.

```js
app.storageQueue("queueConsumerHandler", {
    queueName: "blob-processing-queue",
    connection: "AzureWebJobsStorage",
    extraOutputs: [responseQueueOutput], // Pass the declared output binding
    handler: async (queueItem, context) => {
        context.log(`Queue trigger processed message: ${queueItem}`);
        ...
        ...
        ...
    }
});    
```

**Conclusion:**
This is a straightforward queue, but Queue Storage has several configuration options and operational characteristics inherited from its distributed, at-least-once processing model.

### <a name="p5.4.">5.4. Additional Azure Queue Storage considerations</a>

- [Poison-message handling](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript#poison-messages)

```text
When a queue trigger function fails, Azure Functions retries the function up to five times for a given queue message, including the first try. If all five attempts fail, the functions runtime adds a message to a queue named <originalqueuename>-poison. You can write a function to process messages from the poison queue by logging them or sending a notification that manual attention is needed.

To handle poison messages manually, check the dequeueCount of the queue message.
```

If all five processing attempts fail, Azure Functions moves the message to a poison queue named **"<original-queue-name>-poison"**. This is useful for isolating repeatedly failing messages.


It is also important to understand [visibility timeout](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript#peek-lock), which controls how long a dequeued message remains hidden before it becomes available for processing again.


It is also important to understand the [polling algorithm](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript#polling-algorithm), which uses exponential backoff when queue operations or message processing fail.

The billing behavior for this polling depends on the hosting plan:
```text
In regards to billing when hosting function apps in the Consumption plan, you are not charged for time spent polling by the runtime.
```

Queue concurrency can be configured as described in [Concurrency](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue-trigger?tabs=python-v2%2Cisolated-process%2Cnodejs-v4%2Cextensionv5&pivots=programming-language-javascript#concurrency).


The queue settings are configured in host.json. See [host.json](https://learn.microsoft.com/en-us/azure/azure-functions/functions-bindings-storage-queue?tabs=isolated-process%2Cextensionv5%2Cextensionv3&pivots=programming-language-javascript#host-json):

```json
{
    "version": "2.0",
    "extensions": {
        "queues": {
            "maxPollingInterval": "00:00:02",
            "visibilityTimeout" : "00:00:30",
            "batchSize": 16,
            "maxDequeueCount": 5,
            "newBatchThreshold": 8,
            "messageEncoding": "base64"
        }
    }
}
```
## <a name="p6">6. Working with a local function project</a>

### <a name="p6.1.">6.1. Create a function template</a>

```bash
# general form
func init <projectName> --worker-runtime <runtime> --model <model> --language <lang> --docker
# example
func init  az-app01 --worker-runtime node --model v4 --language javascript

```


The command-line options are:

```text
    --worker-runtime <runtime> — specifies the runtime environment (for example, node, dotnet, python, powershell, or custom)
    --model <model> — for Node.js, specify the programming model:
    v4 (modern isolated model, recommended)
    v3 (classic model)
    --language <lang> — programming language (for example, javascript or typescript)
    --docker — creates a Dockerfile for containerization

```

Documentation:
[Azure Functions Core Tools: func init](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference?tabs=v2#func-init)

### <a name="p6.2.">6.2. Create a function</a>

For example, create an HTTP-triggered function named **listPayments**:

```bash

func new --name listPayments --template "HTTP trigger" --authlevel "anonymous"
```

### <a name="p6.3.">6.3. Run functions locally</a>

- Run from the command line:

```bash

    func start -- port 7072

```

or press F5 to use the Visual Studio Code debugger.

## <a name="p7">7. Publishing a local project to the cloud without CI/CD</a>


### <a name="p7.1.">7.1. Sign in to Azure</a>

```bash
az login --tenant  <YOUR_TENANT_ID>
```

### <a name="p7.2.">7.2. Publish the local az-app01 project to Azure</a>

This allows you to quickly deploy functions to Azure without setting up CI/CD.

**The first method publishes the current directory directly to Azure.**

This method is simple, but it also uploads files that are not part of the application code: local configuration and secrets, documentation, and Visual Studio Code files. It can be used for an initial test, but it is not recommended for a normal project because it is not safe.

```bash
func azure functionapp publish az-app01
```

**Advanced publish options:**

```text
--python / --javascript / --typescript — specifies the language (usually unnecessary if the project is already initialized)
--publish-local-settings — also publishes local settings (local.settings.json)
--overwrite-settings — overwrites settings in Azure
--no-build — skips the build before publishing
--force — ignores warnings
--build remote — builds and downloads packages remotely
```

**Documentation:**
[Azure Functions Core Tools: func azure functionapp publish](https://learn.microsoft.com/en-us/azure/azure-functions/functions-core-tools-reference?tabs=v2#func-azure-functionapp-publish)


**Deployment considerations**
- If you use a Flex Consumption plan, the platform supports Python or Node.js functions only on Linux.
- With a Consumption or other supported plan, you may be able to choose Linux or Windows.
- When running `func azure functionapp publish <appname>` without additional options, the node_modules directory is not available from the deployed package for Node.js unless dependencies are handled as part of deployment.
The following output shows a successful deployment without a remote build:
```text
func azure functionapp publish signapp --javascript
Getting site publishing info...
[2025-07-28T13:08:18.831Z] Starting the function app deployment...
[2025-07-28T13:08:18.838Z] Creating archive for current directory...
Uploading 17,97 MB [##############################################################################]
Deployment in progress, please wait...
Starting deployment pipeline.
[Kudu-SourcePackageUriDownloadStep] Skipping download. Zip package is present at /tmp/zipdeploy/cfec8035-487f-4615-bc27-d46c120a8598.zip
[Kudu-ValidationStep] starting.
[Kudu-ValidationStep] completed.
[Kudu-ExtractZipStep] starting.
[Kudu-ExtractZipStep] completed.
[Kudu-ContentValidationStep] starting.
[Kudu-ContentValidationStep] completed.
[Kudu-PreBuildValidationStep] Skipping pre-build validation (remotebuild = false).
[Kudu-OryxBuildStep] Skipping oryx build (remotebuild = false).
[Kudu-PostBuildValidationStep] starting.
[Kudu-PostBuildValidationStep] completed.
[Kudu-PackageZipStep] starting.
[Kudu-PackageZipStep] completed.
[Kudu-UploadPackageStep] starting.
[Kudu-UploadPackageStep] completed. Uploaded package to storage successfully.
[Kudu-RemoveWorkersStep] starting.
[Kudu-RemoveWorkersStep] completed.
[Kudu-SyncTriggerStep] starting.
[Kudu-CleanUpStep] starting.
[Kudu-CleanUpStep] completed.
Finished deployment pipeline.
[Kudu-SyncTriggerStep] completed.
Checking the app health...Host status endpoint: https://signapp-aaaaaaa.central-01.azurewebsites.net/admin/host/status
. done
Host status: {"id":"3c8caf2420c0cf94a7e7c0f70f60d57b","state":"Running","version":"4.1040.300.0","versionDetails":"4.1040.300-dev.0.0+ade5fa023e0d9c727872871669fd9454a67ec69d","platformVersion":"","instanceId":"29271521-a5bb-482f-8a4c-d6fc27688412","computerName":"","processUptime":28312353,"functionAppContentEditingState":"NotAllowed","extensionBundle":{"id":"Microsoft.Azure.Functions.ExtensionBundle","version":"4.24.2"}}
[2025-07-28T13:10:29.133Z] The deployment was successful!
Functions in signapp:
```
- Running the publish command with remote build is an alternative when dependencies must be restored or built in Azure:

```bash
func azure functionapp publish <appname> --build remote --javascript
```
Here's a published quote:

```text
func azure functionapp publish signapp --build remote --javascript
Getting site publishing info...
[2025-07-28T12:54:48.025Z] Starting the function app deployment...
[2025-07-28T12:54:48.032Z] Creating archive for current directory...
Performing remote build for functions project.
Uploading 17,97 MB [##############################################################################]
Deployment in progress, please wait...
Starting deployment pipeline.
[Kudu-SourcePackageUriDownloadStep] Skipping download. Zip package is present at /tmp/zipdeploy/3eb79cde-e164-4fee-b5f7-2df872ff0e2c.zip
[Kudu-ValidationStep] starting.
[Kudu-ValidationStep] completed.
[Kudu-ExtractZipStep] starting.
[Kudu-ExtractZipStep] completed.
[Kudu-ContentValidationStep] starting.
[Kudu-ContentValidationStep] completed.
[Kudu-PreBuildValidationStep] starting.
[Kudu-PreBuildValidationStep] completed.
[Kudu-OryxBuildStep] starting.
[Kudu-OryxBuildStep] completed.
[Kudu-PostBuildValidationStep] starting.
[Kudu-PostBuildValidationStep] completed.
[Kudu-PackageZipStep] starting.
[Kudu-PackageZipStep] completed.
[Kudu-UploadPackageStep] starting.
[Kudu-UploadPackageStep] completed. Uploaded package to storage successfully.
[Kudu-RemoveWorkersStep] starting.
[Kudu-RemoveWorkersStep] completed.
[Kudu-SyncTriggerStep] starting.
[Kudu-CleanUpStep] starting.
[Kudu-CleanUpStep] completed.
Finished deployment pipeline.
Checking the app health...Host status endpoint: https://signapp-aaaaaaaa.central-01.azurewebsites.net/admin/host/status
. done
Host status: {"id":"3c8caf2420c0cf94a7e7c0f70f60d57b","state":"Running","version":"4.1040.300.0","versionDetails":"4.1040.300-dev.0.0+ade5fa023e0d9c727872871669fd9454a67ec69d","platformVersion":"","instanceId":"33589783-7d5e-41ec-91ca-19cbc01f8c2b","computerName":"","processUptime":13210109,"functionAppContentEditingState":"NotAllowed","extensionBundle":{"id":"Microsoft.Azure.Functions.ExtensionBundle","version":"4.24.2"}}
[2025-07-28T12:58:48.955Z] The deployment was successful!
Functions in signapp:
    downloadBlob - [httpTrigger]
        Invoke url: https://signapp-aaaaa.central-01.azurewebsites.net/api/downloadblob

    ListBlobs - [httpTrigger]
        Invoke url: https://signapp-aaaa.central-01.azurewebsites.net/api/listblobs

    uploadBlob - [httpTrigger]
        Invoke url: https://signapp-aaaa.central-01.azurewebsites.net/api/uploadblob

```


**The second method deploys a prebuilt ZIP archive to Azure.**

When preparing the ZIP archive, include only the files required to run the local project:

```bash
az functionapp deployment source config-zip -g <your-cloud-resource-group> -n <your-function-app-name-in-the-cloud> --src <full-path-to-your-zip-file>

```

**Documentation:**
[az functionapp deployment source config](https://learn.microsoft.com/en-us/cli/azure/functionapp/deployment/source?view=azure-cli-latest#az-functionapp-deployment-source-config)


Do not include node_modules in the prepared archive. When deploying with a ZIP package, Azure does not run the usual local `npm install` command. Ensure that the local development platform and the Azure hosting platform use the same operating system and runtime to avoid platform-specific issues.

After deployment, check the application setting **WEBSITE_RUN_FROM_PACKAGE**. Set it to **1** when the function app is running from a package.
Deployment packages can also consume storage space. Remove unused blobs and queues to avoid quota or storage problems.


<kbd><img src="doc/pic-06.png" /></kbd>
<p style="text-align: center;"><a name="pic-06">pic-06</a></p>


<kbd><img src="doc/pic-07.png" /></kbd>
<p style="text-align: center;"><a name="pic-07">pic-07</a></p>

### <a name="p7.3.">7.3. Get the list of deployed functions</a>

After deployment, verify which functions were deployed:

```bash
func azure functionapp list-functions az-app02 --show-keys

```
The output will look like this:

```text
....\az200-funcs>func azure functionapp list-functions az-app02 --show-keys
Functions in az-app02:
    appBlobHandler - [blobTrigger]

    blobEventHandler - [blobTrigger]

    createPayment - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/createpayment

    deletePayment - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/deletepayment

    downloadBlob - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/downloadblob

    downloadmultyBlob - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/downloadmultyblob

    listPayments - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/listpayments

    queueConsumerHandler - [queueTrigger]

    timerFunc - [timerTrigger]

    uploadBlob - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/uploadblob

    uploadReport - [httpTrigger]
        Invoke url: https://az-app02-............-01.azurewebsites.net/api/uploadreport

```


### <a name="p7.4.">7.4. Stream Function App logs in Azure</a>

This command connects to the log stream of the az-app01 Function App in Azure and displays logs in real time.

**Usage:**

Open a terminal in the project directory.
Run the command:

```bash
func azure functionapp logstream az-app01
```
This lets you see all logs generated while the functions execute (for example, through context.log and context.error) in real time.


Documentation:
[Log streaming for Azure Functions](https://learn.microsoft.com/en-us/azure/azure-functions/functions-monitoring#stream-logs)



