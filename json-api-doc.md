# JSON API Documentation

## Endpoints

When BBDown is started in server mode, it launches a local HTTP server with the following API endpoints:

### List all tasks
**Endpoint:** `/get-tasks/`

**Method:** GET

**Description:** Returns all tasks, including running and finished tasks.

**Response:** JSON `DownloadTaskCollection`.

### List running tasks
**Endpoint:** `/get-tasks/running`

**Method:** GET

**Description:** Returns all currently running tasks.

**Response:** JSON `List<DownloadTask>`.

### List finished tasks
**Endpoint:** `/get-tasks/finished`

**Method:** GET

**Description:** Returns all finished tasks.

**Response:** JSON `List<DownloadTask>`.

### Get a specific task
**Endpoint:** `/get-tasks/{id}`

**Method:** GET

**Description:** Returns details for a specific task by video AID.

**Parameters:**
- `{id}` (path parameter): Video AID

**Response:** JSON `DownloadTask` if found, otherwise `404 Not Found`.

### Add a task
**Endpoint:** `/add-task`

**Method:** POST

**Description:** Adds a new download task to the list.

**Request Body:** JSON object matching `MyOption`. Not all fields are required; only `Url` is mandatory.

**Response:**
- `200 OK` if the request is valid and the task is added.
- `400 Bad Request` with error message `"输入有误"` if the request is invalid.

### Remove all finished tasks
**Endpoint:** `/remove-finished`

**Method:** GET

**Description:** Removes all finished tasks.

**Response:** `200 OK`.

### Remove failed finished tasks
**Endpoint:** `/remove-finished/failed`

**Method:** GET

**Description:** Removes all finished tasks that failed (`IsSuccessful == false`).

**Response:** `200 OK`.

### Remove a specific finished task
**Endpoint:** `/remove-finished/{id}`

**Method:** GET

**Description:** Removes a specific finished task by video AID.

**Parameters:**
- `{id}` (path parameter): Video AID

**Response:** Always returns `200 OK`, whether or not a matching task exists.

## Data Structures

### `DownloadTask`
Represents a single download task.

**Fields:**
- `Aid` `<string>`: Parsed video AID; unique identifier for running tasks (duplicates are allowed in finished tasks).
- `Url` `<string>`: Requested URL or identifier (`av|bv|BV|ep|ss`).
- `TaskCreateTime` `<long>`: Task creation time (Unix timestamp in seconds, local time zone).
- `Title` `<string?>`: Video title.
- `Pic` `<string?>`: Video cover image URL.
- `VideoPubTime` `<long?>`: Video publish time (Unix timestamp in seconds).
- `TaskFinishTime` `<long?>`: Task completion time (Unix timestamp in seconds, local time zone).
- `Progress` `<double>`: Download progress between `0` and `1`.
- `DownloadSpeed` `<double>`: Download speed in bytes/sec (latest instantaneous speed while running; average speed after completion).
- `TotalDownloadedBytes` `<double>`: Total downloaded bytes (slightly smaller than final file size after completion).
- `IsSuccessful` `<bool>`: Whether the task completed successfully.

### `DownloadTaskCollection`
Contains lists of running and finished tasks.

**Fields:**
- `Running` `<List<DownloadTask>>`: Currently running tasks.
- `Finished` `<List<DownloadTask>>`: Finished tasks.

### `MyOption`

See [BBDown/MyOption.cs](./BBDown/MyOption.cs). Its properties map almost one-to-one with command-line options.

### Notes
- Due to the progress reporting interval, `TotalDownloadedBytes` may be slightly smaller than the actual downloaded file size (roughly 1 second of download speed less).
- There is currently no clean cancellation mechanism for an individual task once submitted; it will run until it succeeds or fails.
- There is currently no concurrency limit on simultaneous tasks. Submitting many tasks rapidly will run them all at once, so take care not to exhaust system resources.

### Examples

#### Add a task by BV ID

```shell
curl -X POST -H 'Content-Type: application/json' -d '{ "Url": "BV1qt4y1X7TW" }' http://localhost:58682/add-task
```

#### Download to a custom path

Windows:
```shell
curl -X POST -H 'Content-Type: application/json' -d '{ "Url": "BV1qt4y1X7TW", "FilePattern": "C:\\Downloads\\<videoTitle>[<dfn>]" }' http://localhost:58682/add-task
```

Unix-like:
```shell
curl -X POST -H 'Content-Type: application/json' -d '{ "Url": "BV1qt4y1X7TW", "FilePattern": "/Downloads/<videoTitle>[<dfn>]" }' http://localhost:58682/add-task
```
