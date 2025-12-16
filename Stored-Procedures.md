This section provides detailed documentation for each stored procedure in the WarrantyBee database.

---

## `usp_GetCountries`

This stored procedure retrieves a list of all countries with their associated currencies, states, cultures, and timezones.

### Parameters

This stored procedure takes no parameters.

### Return Value

Returns a result set with one row for each country. Each row contains the following columns:

- `id`: The country ID.
- `iso2_code`: The 2-letter ISO country code.
- `iso3_code`: The 3-letter ISO country code.
- `numeric_code`: The 3-digit ISO country code.
- `name`: The common name of the country.
- `official_name`: The official name of the country.
- `capital`: The capital of the country.
- `phone_code`: The international phone code for the country.
- `currency`: A JSON object containing details about the country's currency.
- `states`: A JSON array of states or provinces within the country.
- `cultures`: A JSON array of cultures associated with the country.
- `timezones`: A JSON array of timezones used in the country.

---

## `usp_ChangePassword`

This stored procedure changes a user's password after verifying the old password.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_user_id | BIGINT | Required. The user's unique identifier. |
| in_old_password | VARCHAR(1024) | Required. The user's current password. |
| in_new_password | VARCHAR(1024) | Required. The new password to set. |

### Return Value

Returns a result set with a `status` (0 for success, 1 for error, -1 for password mismatch) and a `message`.

---

## `usp_GetCultures`

This stored procedure retrieves a list of cultures, optionally filtered by ID or language ID.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_id | BIGINT UNSIGNED | Optional. The ID of the culture to retrieve. |
| in_language_id | BIGINT UNSIGNED | Optional. The ID of the language to retrieve cultures for. |

### Return Value

Returns a result set containing the following columns:

- `id`: The culture ID.
- `iso_code`: The culture's ISO code (e.g., 'en-US').
- `rtl`: A boolean indicating if the language is right-to-left.
- `language_id`: The ID of the associated language.
- `country_id`: The ID of the associated country.
- `name`: The name of the associated country.
- `language_name`: The name of the associated language.
- `language_iso_code`: The ISO code of the associated language.
- `language_native_name`: The native name of the associated language.

---

## `usp_GetCurrencies`

This stored procedure retrieves a list of currencies, optionally filtered by ID.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_id | BIGINT UNSIGNED | Optional. The ID of the currency to retrieve. |

### Return Value

Returns a result set containing the following columns:

- `id`: The currency ID.
- `iso_code`: The 3-letter ISO currency code.
- `numeric_code`: The 3-digit ISO currency code.
- `name`: The name of the currency.
- `symbol`: The symbol for the currency.
- `minor_unit`: The number of decimal places for the minor unit.

---

## `usp_GetOtp`

This stored procedure retrieves the most recent, valid one-time password (OTP) for a given recipient and type. An OTP is considered valid if it was created within the last 10 minutes. After retrieving the OTP, this procedure marks all other OTPs for the same recipient and type as void.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_recipient | VARCHAR(255) | Required. The email address or phone number of the recipient. |
| in_recipient_id | BIGINT UNSIGNED | Optional. The user ID of the recipient. |
| in_type | TINYINT | Required. The type of OTP to retrieve. |

### Return Value

Returns a result set containing the following columns for the valid OTP:

- `id`: The OTP ID.
- `value`: The hashed OTP value.
- `recipient`: The recipient's identifier (email or phone).
- `recipient_id`: The user ID of the recipient.
- `type`: The type of the OTP.

If an error occurs (e.g., missing parameters), it returns a result set with a `status` of 1 and an error `message`. On success, it returns a status of 0 and then the OTP data.

---

## `usp_GetStates`

This stored procedure retrieves a list of states, optionally filtered by state ID or country ID.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_id | BIGINT UNSIGNED | Optional. The ID of the state to retrieve. |
| in_country_id | BIGINT UNSIGNED | Optional. The ID of the country to retrieve states for. |

### Return Value

Returns a result set containing the following columns:

- `id`: The state ID.
- `name`: The name of the state.
- `official_name`: The official name of the state.
- `iso_code`: The ISO code of the state.
- `capital`: The capital of the state.
- `phone_code`: The phone code of the state.
- `country_id`: The ID of the associated country.
- `timezone_id`: The ID of the associated timezone.
- `timezone_name`: The name of the associated timezone.
- `timezone_abbreviation`: The abbreviation of the associated timezone.
- `timezone_utc_offset_minutes`: The UTC offset in minutes of the associated timezone.
- `timezone_observes_dst`: A boolean indicating if the timezone observes DST.
- `timezone_current_offset_minutes`: The current UTC offset in minutes of the associated timezone.

---

## `usp_GetTimeZones`

This stored procedure retrieves a list of timezones, optionally filtered by ID.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_id | BIGINT UNSIGNED | Optional. The ID of the timezone to retrieve. |

### Return Value

Returns a result set containing the following columns:

- `id`: The timezone ID.
- `name`: The name of the timezone.
- `abbreviation`: The abbreviation of the timezone.
- `utc_offset_minutes`: The UTC offset in minutes.
- `observes_dst`: A boolean indicating if the timezone observes DST.
- `current_offset_minutes`: The current UTC offset in minutes.

---

## `usp_GetUser`

This stored procedure retrieves a single user's complete profile information.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_id | BIGINT UNSIGNED | Optional. The ID of the user to retrieve. |
| in_email | VARCHAR(255) | Optional. The email of the user to retrieve. |

Either `in_id` or `in_email` must be provided.

### Return Value

Returns a result set with a single row containing the user's full profile, including details from `tblUsers`, `tblUserProfiles`, and related tables. It also includes the user's role and a comma-separated list of permissions.

---

## `usp_GetUserPasswords`

This stored procedure retrieves the current password from `tblUsers` and all old passwords from `tblPasswordLogs` for a given user.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_user_id | BIGINT UNSIGNED | Required. The identifier of the user. |

### Return Value

Returns a single column result set named `password` containing the user's current and previous password hashes.

---

## `usp_RegisterUser`

This stored procedure handles new user registration, creating records in both `tblUsers` and `tblUserProfiles`.

### Parameters

This procedure takes a large number of parameters corresponding to the columns in `tblUsers` and `tblUserProfiles`. Key parameters include `in_firstname`, `in_lastname`, `in_email`, `in_password`, and address information.

### Return Value

On success, it returns the `inserted_id` of the new user. On failure, it returns `NULL` for the ID and an error `message`.

---

## `usp_ResetPassword`

This stored procedure resets a user's password. It also stores the old password in `tblPasswordLogs`. A user can reset password once in 10 minutes.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_user_id | INT | Required. The user's identifier. |
| in_new_password | VARCHAR(255) | Required. The new password to set. |

### Return Value

Returns a `status` (0 for success, 1 for error, -1 for recent update) and a `message`.

---

## `usp_StoreLoginToken`

This stored procedure stores a login token for a user, used for 'Remember Me' functionality.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_user_id | INT | Required. The user's identifier. |
| in_token | VARCHAR(255) | Required. The login token to store. |

### Return Value

Returns a `status` (0 for success, 1 for error) and a `message`.

---

## `usp_StoreOtp`

This stored procedure stores a new One-Time Password (OTP) for a given recipient, deleting any previous OTPs of the same type for that recipient.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_value | VARCHAR(255) | Required. The OTP value to store. |
| in_recipient | VARCHAR(255) | Required. The recipient's email address or phone number. |
| in_recipient_id | BIGINT UNSIGNED | Optional. The recipient's user identifier. |
| in_type | TINYINT | Required. The type/category of the OTP. |

### Return Value

Returns the `id` of the newly inserted OTP and a success `message`.

---

## `usp_UpdateUser`

This stored procedure updates a user's basic information, such as first name, last name, and email. It functions as a PATCH operation, only updating the fields for which non-NULL values are provided.

### Parameters

| Parameter | Data Type | Description |
|---|---|---|
| in_user_id | BIGINT | Required. The user's unique identifier. |
| in_firstname | VARCHAR(128) | Optional. The user's new first name. |
| in_lastname | VARCHAR(128) | Optional. The user's new last name. |
| in_email | VARCHAR(255) | Optional. The user's new email. |

### Return Value

Returns a `success` status (1 for success, 0 for failure) and a `message`.

---

## `usp_UpdateUserProfile`

This stored procedure updates a user's profile information. It functions like a PATCH operation, only updating the fields for which non-NULL values are provided.

### Parameters

This procedure accepts parameters for all fields in the `tblUserProfiles` table, such as `in_address_line1`, `in_phone_number`, `in_country_id`, etc.

### Return Value

Returns a `success` status (1 for success, 0 for failure) and a `message`.

---
---

## Master Procedures

The following procedures are used internally for database migrations and schema management. They provide a way to make schema changes programmatically and are not intended for general application use.

### `usp_AddCheck`

Adds or updates a check constraint on a table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_name` (VARCHAR(64)): Optional. The name of the column for the check. If NULL, it's a table-level constraint.
    - `in_check_expr` (VARCHAR(512)): The check expression (e.g., '`age` > 0').

### `usp_AddColumn`

Adds a column to a table if it does not already exist.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_name` (VARCHAR(64)): The name of the column to add.
    - `in_data_type` (VARCHAR(64)): The data type of the new column.
    - `in_default_value` (VARCHAR(255)): The default value for the column.
    - `in_required` (BOOLEAN): Whether the column is required (NOT NULL).

### `usp_AlterColumn`

Alters the data type, nullability, and default value of a column in a specified table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table to alter.
    - `in_column_name` (VARCHAR(64)): The name of the column to modify.
    - `in_data_type` (VARCHAR(64)): The new data type (e.g., 'VARCHAR(500)'). NULL to keep existing.
    - `in_required` (BOOLEAN): TRUE for NOT NULL, FALSE for NULL. NULL to keep existing.
    - `in_default_value` (VARCHAR(255)): New default value. NULL to keep existing, 'NULL' string to set DEFAULT NULL.

### `usp_AutoIncrement`

Alters a column to make it `AUTO_INCREMENT`.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_name` (VARCHAR(64)): The name of the column to modify. It must be an integer type.

### `usp_CreateForeignKey`

Creates a foreign key constraint.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table to alter.
    - `in_column_name` (VARCHAR(64)): The column to be set as the foreign key.
    - `in_ref_table_name` (VARCHAR(64)): The referenced table.
    - `in_ref_column_name` (VARCHAR(64)): The referenced column in the referenced table.

### `usp_CreateIndex`

Creates an index on one or more columns.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_index_columns` (VARCHAR(255)): Comma-separated list of columns to include in the index.

### `usp_CreatePrimaryKey`

Creates a primary key constraint.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_name` (VARCHAR(64)): The name of the column to set as the primary key.
    - `in_constraint_name` (VARCHAR(64)): The name to assign to the primary key constraint.

### `usp_CreateTable`

Creates a new table with a standard set of columns (`id`, `internal_id`, `created_by`, `updated_by`, `created_at`, `updated_at`, `void`).

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table to create.

### `usp_CreateUniqueKey`

Creates or replaces a unique constraint on one or more columns.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_names` (VARCHAR(255)): Comma-separated column names to include in the unique key.

### `usp_DropColumn`

Drops a column from a table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_name` (VARCHAR(64)): The name of the column to drop.

### `usp_DropConstraint`

Drops a constraint (PRIMARY KEY, UNIQUE, FOREIGN KEY, or CHECK) from a table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_constraint_name` (VARCHAR(128)): The name of the constraint to drop.

### `usp_MarkRequired`

Sets or unsets the `NOT NULL` constraint on a column.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_column_name` (VARCHAR(64)): The name of the column.
    - `in_required` (BOOLEAN): `TRUE` to make the column `NOT NULL`, `FALSE` to allow `NULL`.

### `usp_RenameColumn`

Renames a column.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.
    - `in_old_column_name` (VARCHAR(64)): The current name of the column.
    - `in_new_column_name` (VARCHAR(64)): The new name for the column.

### `usp_ResetAutoIncrement`

Resets the auto-increment value of a table.

- **Parameters:**
    - `in_table_name` (VARCHAR(64)): The name of the table.