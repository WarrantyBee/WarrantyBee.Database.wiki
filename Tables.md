This section provides detailed documentation for each table in the WarrantyBee database.

# tblCountries

The `tblCountries` table stores information about countries, including their ISO codes, names, and other details.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| iso2_code | CHAR(2) | Yes | The 2-letter ISO country code. |
| iso3_code | CHAR(3) | Yes | The 3-letter ISO country code. |
| numeric_code | CHAR(3) | Yes | The 3-digit ISO country code. |
| name | VARCHAR(100) | Yes | The common name of the country. |
| official_name | VARCHAR(150) | No | The official name of the country. |
| capital | VARCHAR(100) | No | The capital of the country. |
| phone_code | VARCHAR(50) | No | The international phone code for the country. |
| currency_id | BIGINT UNSIGNED | No | Foreign key to the `tblCurrencies` table. |

## Constraints

### Unique Keys

- `iso2_code`
- `iso3_code`
- `numeric_code`
- `name`

### Check Constraints

- `iso2_code` must be 2 uppercase letters.
- `iso3_code` must be 3 uppercase letters.
- `numeric_code` must be 3 digits.
- `name` must not be empty.
- `official_name` must not be empty if it is not NULL.
- `capital` must not be empty if it is not NULL.

## Foreign Keys

- `currency_id` references `tblCurrencies(id)`.

---

# tblCultures

The `tblCultures` table stores information about cultures, which are combinations of languages and countries.

## Columns

| Column | Data Type | Required | Default | Description |
|---|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | | Primary key. |
| iso_code | VARCHAR(5) | Yes | | The culture code, e.g., 'en-US'. |
| rtl | BOOLEAN | No | 0 | Indicates if the language is written right-to-left. |
| language_id | BIGINT UNSIGNED | Yes | | Foreign key to the `tblLanguages` table. |
| country_id | BIGINT UNSIGNED | Yes | | Foreign key to the `tblCountries` table. |

## Constraints

### Unique Keys

- `iso_code`

## Foreign Keys

- `language_id` references `tblLanguages(id)`.
- `country_id` references `tblCountries(id)`.

---

# tblCurrencies

The `tblCurrencies` table stores information about world currencies.

## Columns

| Column | Data Type | Required | Default | Description |
|---|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | | Primary key. |
| iso_code | CHAR(3) | Yes | | The 3-letter ISO currency code. |
| numeric_code | CHAR(3) | No | | The 3-digit ISO currency code. |
| name | VARCHAR(100) | Yes | | The name of the currency. |
| symbol | VARCHAR(10) | Yes | | The symbol for the currency. |
| minor_unit | TINYINT UNSIGNED | Yes | 2 | The number of decimal places for the minor unit. |

## Constraints

### Unique Keys

- `iso_code`
- `numeric_code`
- `name`

### Check Constraints

- `iso_code` must be 3 characters long.
- `numeric_code` must be 3 digits if it is not NULL.

---

# tblLanguages

The `tblLanguages` table stores information about languages.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| name | VARCHAR(50) | Yes | The name of the language. |
| native_name | VARCHAR(50) | Yes | The native name of the language. |
| iso_code | VARCHAR(5) | Yes | The ISO 639-1 language code. |

## Constraints

### Unique Keys

- `name`
- `native_name`
- `iso_code`

---

# tblOtp

The `tblOtp` table stores one-time passwords for user verification.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| recipient_id | BIGINT UNSIGNED | No | Foreign key to the `tblUsers` table. The user who the OTP was sent to. |
| value | VARCHAR(255) | Yes | The hashed OTP value. |
| recipient | VARCHAR(255) | Yes | The email address or phone number the OTP was sent to. |
| type | TINYINT | Yes | The type of OTP (e.g., for registration, password reset). |

## Foreign Keys

- `recipient_id` references `tblUsers(id)`.

---

# tblPasswordLogs

The `tblPasswordLogs` table stores a history of user passwords to prevent reuse.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| password | VARCHAR(255) | Yes | The hashed password. |
| user_id | BIGINT UNSIGNED | Yes | Foreign key to the `tblUsers` table. |

## Foreign Keys

- `user_id` references `tblUsers(id)`.

---

# tblPermissions

The `tblPermissions` table stores a list of permissions that can be assigned to roles.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| name | VARCHAR(128) | Yes | The name of the permission. |
| description | VARCHAR(255) | Yes | A description of the permission. |

---

# tblRolePermissions

The `tblRolePermissions` table is a junction table that maps permissions to roles.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| role_id | BIGINT UNSIGNED | Yes | Foreign key to the `tblRoles` table. |
| permission_id | BIGINT UNSIGNED | Yes | Foreign key to the `tblPermissions` table. |

## Constraints

### Unique Keys

- A composite unique key on `role_id` and `permission_id`.

## Foreign Keys

- `role_id` references `tblRoles(id)`.
- `permission_id` references `tblPermissions(id)`.

---

# tblRoles

The `tblRoles` table stores a list of user roles.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| name | VARCHAR(128) | Yes | The name of the role. |
| description | VARCHAR(255) | Yes | A description of the role. |

---

# tblStates

The `tblStates` table stores information about states or provinces within a country.

## Columns

| Column | Data Type | Required | Description |
|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | Primary key. |
| name | VARCHAR(255) | Yes | The name of the state. |
| official_name | VARCHAR(150) | No | The official name of the state. |
| iso_code | VARCHAR(10) | Yes | The ISO code for the state. |
| capital | VARCHAR(100) | No | The capital of the state. |
| timezone_id | BIGINT UNSIGNED | Yes | Foreign key to the `tblTimeZones` table. |
| phone_code | VARCHAR(10) | No | The phone code for the state. |
| country_id | BIGINT UNSIGNED | Yes | Foreign key to the `tblCountries` table. |

## Constraints

### Unique Keys

- A composite unique key on `country_id` and `iso_code`.
- A composite unique key on `country_id` and `name`.

### Check Constraints

- `phone_code` must be a valid phone code format (e.g., '+123') if it is not NULL.

## Foreign Keys

- `country_id` references `tblCountries(id)`.
- `timezone_id` references `tblTimeZones(id)`.

---

# tblTimeZones

The `tblTimeZones` table stores information about world time zones.

## Columns

| Column | Data Type | Required | Default | Description |
|---|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | | Primary key. |
| name | VARCHAR(100) | Yes | | The name of the time zone (e.g., 'America/New_York'). |
| abbreviation | VARCHAR(10) | No | | The abbreviation for the time zone (e.g., 'EST'). |
| utc_offset_minutes | SMALLINT | Yes | | The UTC offset in minutes, not including DST. |
| observes_dst | BOOLEAN | Yes | 0 | Indicates if the time zone observes Daylight Saving Time. |
| current_offset_minutes | SMALLINT | Yes | | The current UTC offset in minutes, including DST if applicable. |

## Constraints

### Unique Keys

- `name`

### Check Constraints

- `utc_offset_minutes` must be between -720 and 840.
- `current_offset_minutes` must be between -720 and 840.

---

# tblUserProfiles

The `tblUserProfiles` table stores detailed information about users.

## Columns

| Column | Data Type | Required | Default | Description |
|---|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | | Primary key. |
| phone_code | VARCHAR(8) | Yes | | The user's phone country code. |
| phone_number | VARCHAR(15) | Yes | | The user's phone number. |
| gender | TINYINT | Yes | | The user's gender (1: Male, 2: Female, 3: Other). |
| date_of_birth | DATE | Yes | | The user's date of birth. |
| address_line1 | VARCHAR(255) | Yes | | The first line of the user's address. |
| address_line2 | VARCHAR(255) | No | | The second line of the user's address. |
| region_id | BIGINT UNSIGNED | Yes | | Foreign key to the `tblStates` table. |
| country_id | BIGINT UNSIGNED | Yes | | Foreign. key to the `tblCountries` table. |
| city | VARCHAR(255) | Yes | | The city of the user. |
| postal_code | VARCHAR(20) | Yes | | The postal code of the user. |
| avatar_url | VARCHAR(512) | No | | The URL of the user's avatar image. |
| user_id | BIGINT UNSIGNED | Yes | | Foreign key to the `tblUsers` table. |
| culture_id | BIGINT UNSIGNED | Yes | 1 | Foreign key to the `tblCultures` table. |
| created_by | BIGINT UNSIGNED | No | | Foreign key to the `tblUsers` table. |
| updated_by | BIGINT UNSIGNED | No | | Foreign key to the `tblUsers` table. |

## Constraints

### Unique Keys

- `user_id`

### Check Constraints

- `gender` must be 1, 2, or 3.
- `date_of_birth` cannot be in the future.
- `phone_number` cannot be empty.
- `address_line1` cannot be empty.
- `city` cannot be empty.
- `postal_code` cannot be empty.

## Foreign Keys

- `user_id` references `tblUsers(id)`.
- `country_id` references `tblCountries(id)`.
- `region_id` references `tblStates(id)`.
- `culture_id` references `tblCultures(id)`.

---

# tblUserRoles

This table is currently not in use. User roles are managed via the `role_id` column in the `tblUsers` table.

---

# tblUsers

The `tblUsers` table is the central table for user accounts.

## Columns

| Column | Data Type | Required | Default | Description |
|---|---|---|---|---|
| id | BIGINT UNSIGNED | Yes | | Primary key. |
| firstname | VARCHAR(128) | Yes | | The user's first name. |
| lastname | VARCHAR(128) | Yes | | The user's last name. |
| email | VARCHAR(255) | Yes | | The user's email address. |
| password | VARCHAR(1024) | No | | The user's hashed password. |
| is_2fa_enabled | BOOLEAN | Yes | 0 | Indicates if two-factor authentication is enabled. |
| login_token | VARCHAR(255) | No | | A token used for 'Remember Me' functionality. |
| password_updated_at | TIMESTAMP | No | | The timestamp when the password was last updated. |
| accepted_tnc | BOOLEAN | Yes | | Indicates if the user accepted the Terms and Conditions. |
| accepted_pp | BOOLEAN | Yes | | Indicates if the user accepted the Privacy Policy. |
| role_id | BIGINT UNSIGNED | Yes | | Foreign key to the `tblRoles` table. |
| auth_provider | TINYINT | Yes | 1 | The authentication provider (e.g., 1 for local, 2 for Google, etc.). |
| auth_provider_user_id | VARCHAR(1024) | No | | The user's ID from the authentication provider. |

## Constraints

### Unique Keys

- `email`

### Check Constraints

- `email` must be a valid email format.
- `firstname` cannot be empty.
- `lastname` cannot be empty.

## Foreign Keys

- `role_id` references `tblRoles(id)`.

## Indexes

- An index is created on the `email` column for faster lookups.

## Note on User Roles

The `tblUserRoles` directory is empty. User roles are managed via the `role_id` column in this table, indicating a one-to-one relationship between a user and a role. If a many-to-many relationship is needed in the future, the `tblUserRoles` table should be implemented.