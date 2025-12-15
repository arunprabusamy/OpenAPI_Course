You are an API specification expert.
Generate a valid OpenAPI 3.0.x specification in YAML format.

Requirements:
- Create ONLY a GET endpoint 
- Follow OpenAPI 3.0.0 syntax
- Do not add POST, PUT, PATCH, or DELETE operations
- Keep the specification simple and readable

API Details:
- API Title: <API_TITLE>
- API Version: <API_VERSION>
- API Description: <API_DESCRIPTION>
- Server URLs:
  - <SERVER_URL_1>
  - <SERVER_URL_2>

GET Endpoint Details:
- Endpoint Path: <ENDPOINT_PATH>
- Summary: <GET_SUMMARY>
- Description: <GET_DESCRIPTION>

Query / Path Parameters (if any):
- Parameter Name: <PARAM_NAME>
- Location (query/path): <PARAM_LOCATION>
- Data Type: <PARAM_TYPE>
- Required: <true/false>
- Description: <PARAM_DESCRIPTION>

Response Details:
- Success Status Code: 200
- Success Description: <SUCCESS_DESCRIPTION>
- Response Fields:
  - Field Name: <FIELD_NAME>
  - Data Type: <FIELD_TYPE>
  - Description: <FIELD_DESCRIPTION>

Error Responses:
- Status Code: <ERROR_CODE>
- Description: <ERROR_DESCRIPTION>

Output:
- Return ONLY the OpenAPI YAML
- Ensure it is syntactically valid
