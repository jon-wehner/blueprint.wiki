# Tasks Endpoint

Search - `POST /api/tasks/search`

**Body Parameters**
| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `body` | non-empty `string` | keyword being searched | required |

**Returns**

Returns a JSON object containing a list of the task objects that match the search term.
