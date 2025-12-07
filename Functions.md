
This section provides detailed documentation for each function in the WarrantyBee database.

---

## `ufn_ValidateLoginToken`

Validates the login token for a user.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_user_id | BIGINT | The user's identifier. |
| in_token | VARCHAR(255) | The login token to validate. |

### Return Value

Returns `TRUE` if the token is valid for the given user, otherwise `FALSE`.

---

## Master Functions

The following functions are used internally by the master stored procedures for database migrations and schema management. They are not intended for general application use.

### `ufn_DoColumnsExist`

Checks if a comma-separated list of columns exists in a given table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table to check.
    - `in_column_names` (VARCHAR(255)): A comma-separated string of column names.
- **Returns:** `TRUE` if all columns exist, otherwise `FALSE`.

### `ufn_DoesColumnExist`

Checks if a specific column exists in a given table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table to check.
    - `in_column_name` (VARCHAR(64)): The name of the column to check.
- **Returns:** `TRUE` if the column exists, otherwise `FALSE`.

### `ufn_DoesTableExist`

Checks if a specific table exists in the current database.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table to check.
- **Returns:** `TRUE` if the table exists, otherwise `FALSE`.
