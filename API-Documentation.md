# Tasks Endpoint

---

### **Search** - `POST /api/tasks/search`

**Body Parameters**
| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `body` | non-empty `string` | keyword being searched | required |

**Returns**

Returns a JSON object containing a list of the task objects that match the search term.

---

### Create - `POST /api/tasks/create`

**Body Parameters**
| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `task` | non empty `object` | task to create | required |

**Returns**

Returns a Success or fail message.

---

### Delete - `POST /api/tasks/delete`

**Body Parameters**
| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id` | `int` | id of the task to be deleted | required |

**Returns**

Returns a Success or fail message.

---

### Edit - `PUT /api/tasks/:id`

**Body Parameters**
| Parameter | Type | Description | Notes |
| --- | --- | --- | --- |
| `id`, `task` | `int`, non empty `object` | id of the task to be updated | required |

**Returns**

Returns a Success or fail message.

---
