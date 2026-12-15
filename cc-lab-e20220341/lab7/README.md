# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Sek Thorn
- **Student ID:** e20220341
- **Learner Lab user name:** `voclabs/user5623385=SEK_THORN`
- **AWS account:** `8882-1119-3674`
- **Region:** `us-east-1` (N. Virginia)
- **Date completed:** 2026-12-15

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

The `AddFruit` model describes the JSON request body. The POST template maps the three fields to `PutItem`. The write returned `{}`, and the follow-up GET confirmed that green Grapes had the flavor `Sour`.

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

The deployed `GET /fruit/Apple?color=Red` returned `Apple`, `Red`, and `Sweet`.

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

The Regional `FruitsAPI` was deployed to `v1` at `https://totzgwfa9a.execute-api.us-east-1.amazonaws.com/v1`. The endpoint was removed during cleanup.

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. **`Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**

   The primary key combines `Name` (partition key) and `Color` (sort key). Only the pair must be unique. The red Apple has `Flavor = Sweet`, and the green Apple has `Flavor = Sour`. Writing the same pair again with `PutItem` would replace that item.

2. **Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**

   The client uses GET to read a fruit. API Gateway translates that call into the DynamoDB `GetItem` operation, which uses HTTP POST to send a JSON request body containing the table name and key. The operation reads one item.

3. **What does a mapping template do? Where does each value in the GET template come from?**

   The template converts the incoming parameters into DynamoDB’s JSON format. For `GET /fruit/Apple?color=Red`, the template sets `TableName` to the constant `Fruits`. `$input.params('name')` reads `Apple` from the path and sets `Key.Name.S`. `$input.params('color')` reads `Red` from the query string and sets `Key.Color.S`. The `S` fields identify both key values as strings.

4. **What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**

   The deployed endpoint returned **HTTP 200** with a `ValidationException` in the response body. DynamoDB reported that `Color` could not be an empty string. The method marked `color` as required, but the request validator was set to `None`. The template therefore passed an empty sort key to DynamoDB. The default integration response returned the error body with status 200. A client that checked only the status would miss the failure.

5. **This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**

   Direct integration avoids deploying and maintaining a separate Lambda function for a single read or write. A limitation is that validation and error handling must be configured explicitly in API Gateway. The missing-color test shows why a separate error response mapping would be useful.

## Problems and how I solved them

The first calls to the newly deployed URL returned HTTP 403. I checked that `v1` pointed to the deployment and that the API Gateway test invocation returned the red Apple. Retrying the same URL shortly afterward returned HTTP 200 without a configuration change.

## AI note

Codex assisted with the console setup, CloudShell tests, screenshots, and report. The missing-color answer was checked with `curl -i` against the deployed endpoint so that both the status and the error body were visible. A student caption was displayed in the unused center of the console header during capture.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
