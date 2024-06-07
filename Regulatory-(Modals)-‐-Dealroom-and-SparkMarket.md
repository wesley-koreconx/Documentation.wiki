# Upload Files (Endpoint)

#### **GET**

```plaintext
/api/dealroom/file-upload?source_id=${listingId}&document_types[]=${file_upload_string}
```

_If you need to get more than one file, just repeat: "&document_types[]=${file_upload_string}"_:

> **Exemple**
>
> ```js
> listingId = "99999";
> document_types = "['ci.certificate', 'ci.company_bylaws']";
> ```
>
> ```plaintext
> /api/dealroom/file-upload?source_id=99999&document_types[]=ci.certificate&document_types[]=ci.company_bylaws
> ```

#### **POST**:

```plaintext
/api/dealroom/file-upload
```

#### **Payload**:

```json
{
  "source_id": "string",
  "document_type": "string",
  "file": "file", // use this for "single file upload"
  // or
  "files[]": "file" // use this for "multiple file upload" (repeat this line for each file to upload)
}
```

#### **DELETE**

```plaintext
api/dealroom/file-upload?source_id=${listingId}&attachment_id=${fileId}
```

> **Exemple**
>
> ```js
> listingId = "99999";
> fileId = "123456";
> ```
>
> ```plaintext
> `api/dealroom/file-upload?source_id=99999&attachment_id=123456`
> ```

---

# Download Files (Endpoint)

#### **GET**

```js
query = `?slugs[]=${modal_slug}'&files[]=${upload_string}`;
```

```plaintext
/api/dealroom/${listing_id}/download?${query}
```

> **Exemple**
>
> ```js
> listingId = "99999";
> slugs = "['company-information']";
> files = "['ci.certificate', 'ci.company_bylaws']";
> ```
>
> ```plaintext
> /api/dealroom/99999/download?slugs[]=company-information&files[]=ci.certificate&files[]=ci.company_bylaws
> ```

> **NOTE**:
>
> _This query will return a "Blob" that will have "a PDF" with the summary of the modal indicated in "slugs" and the files sent with the string mentioned in "files"_

> Example of code to use in FE to read the BLOB:
>
> ```js
> // creates the download link using the Blob returned by the API
> const url = window.URL.createObjectURL(${BLOB});
> // creates a temporary html element
> const a = document.createElement("a");
> // assigns the link created using Blob,
> a.href = url;
> // defines the name of the download.zip,
> a.download = `${zipName}.zip`;
> document.body.appendChild(a);
> // starts the download
> a.click();
> // removes the temporary html element
> document.body.removeChild(a);
> ```

> **NOTE**:
>
> _The "slugs" parameter is used by BE to generate the PDF of the specified modal, if you didn't want to generate this PDF, just send the empty array_

---

# Legal Section (Section)

![regulatory-legal-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/76f61e5c-f818-4e55-ab3a-6a2f97d98afb)

## Company Information (Modal)

### Details (Tab)

> **Note**:
>
> _In regulatory we are using only 1 request, "Details", the other requests "Media and Address" and "Operation" are no longer used here._

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/details/${listingId}
```

#### **Payload**:

```json
{
  "first_contact_first_name": "string",
  "first_contact_middle_name": "string | null",
  "first_contact_last_name": "string",
  "first_contact_email": "string",
  "first_contact_mobile": "string",
  "first_contact_position": "string",

  // "same_person_for_sec": "boolean", // local variable to toggle inputs (does not exist in the request)
  "second_contact_first_name": "string | null",
  "second_contact_middle_name": "string | null",
  "second_contact_last_name": "string | null",
  "second_contact_email": "string | null",
  "second_contact_mobile": "string | null",
  "second_contact_position": "string | null",

  // "additional_person_for_sec": "boolean", // local variable to toggle inputs (does not exist in the request)
  "third_contact_first_name": "string | null",
  "third_contact_middle_name": "string | null",
  "third_contact_last_name": "string | null",
  "third_contact_email": "string | null",
  "third_contact_mobile": "string | null",
  "third_contact_position": "string | null",

  "legal_entity": "string",
  "company_name": "string",
  "fictitious_name": "string",
  "company_type": "string",
  "company_sector": "string",
  "company_web_site": "string",
  "federal_EIN": "string",
  "company_country": "string",
  "company_state": "string",
  "company_city": "string",
  "company_address_1": "string",
  "company_address_2": "string | null",
  "company_postal_code": "string",
  "time_zone": "string",
  "date_incorporated": "string",
  "date_operations_started": "string",

  // "has_operated_with_other_name": "boolean", // local variable to toggle inputs (does not exist in the request)
  "previous_company_name": "string | null",
  "previous_date_incorporated": "string",
  "previous_date_operations_started": "string",

  "alternative_address": [
    {
      "id": "number", // If you enter an id, the record is updated, if you enter NULL or do not enter the id, a new record will be generated in the database table
      "country": "string",
      "city": "string",
      "state_province": "string",
      "address_1": "string",
      "address_2": "string",
      "postal_code": "string"
      // "is_main": "boolean", // local variable to toggle inputs (does not exist in the request)
    }
  ], // transfer agent section company information modal
  // "all_addresses": "Array" // local variable to join company_address and alternative_address (used on GET only)

  "company_phone_number": "string | null", // transfer agent section company information modal
  "company_country_incorporated": "string", // transfer agent section company information modal
  "company_state_incorporated": "string", // transfer agent section company information modal
  "tax_identification_number": "string | null", // transfer agent section company information modal
  "isin_number": "string | null", // transfer agent section company information modal
  "cusip_number": "string | null", // transfer agent section company information modal
  "private_company_stock_symbol": "string", // transfer agent section company information modal

  "social_medias": {
    "company_linkedin": "string | null",
    "company_twitter": "string | null",
    "company_facebook": "string | null",
    "company_web_site": "string | null",
    "company_google": "string | null" // Is not being displayed (no longer used)
  },
  "operation": {
    "registered_in_state_operated": "boolean",
    "required_registration_in_county_municipality": "boolean",
    "company_registered": "string",
    "merged_with_another_company": "boolean",
    "non_surviving_merged_company_name": "string",
    "bankruptcy_history": "boolean",
    "affiliated_with_another_business_entity": "boolean",
    "controlling_owners_control_other_companies": "boolean",
    "common_subsidiary_of_another_entity": "boolean",
    "has_subsidiaries": "boolean",
    "subsidiaries_list": "string",
    "necessary_permits_for_business_operation": "string",
    "permit_issuing_level": "boolean | null",
    "have_permits": "boolean | null"
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/add-information/${listingId}
```

#### **Payload**:

```json
{
  "first_contact_first_name": "string",
  "first_contact_middle_name": "string | null",
  "first_contact_last_name": "string",
  "first_contact_email": "string",
  "first_contact_mobile": "string",
  "first_contact_position": "string",

  // "same_person_for_sec": "boolean", // local variable to toggle inputs (does not exist in the request)
  "second_contact_first_name": "string | null",
  "second_contact_middle_name": "string | null",
  "second_contact_last_name": "string | null",
  "second_contact_email": "string | null",
  "second_contact_mobile": "string | null",
  "second_contact_position": "string | null",

  // "additional_person_for_sec": "boolean", // local variable to toggle inputs (does not exist in the request)
  "third_contact_first_name": "string | null",
  "third_contact_middle_name": "string | null",
  "third_contact_last_name": "string | null",
  "third_contact_email": "string | null",
  "third_contact_mobile": "string | null",
  "third_contact_position": "string | null",

  "legal_entity": "string",
  "company_name": "string",
  "fictitious_name": "string",
  "company_type": "string",
  "company_sector": "string",
  "company_web_site": "string",
  "federal_EIN": "string",
  "company_country": "string",
  "company_state": "string",
  "company_city": "string",
  "company_address_1": "string",
  "company_address_2": "string | null",
  "company_postal_code": "string",
  "time_zone": "string",
  "date_incorporated": "string",
  "date_operations_started": "string",

  // "has_operated_with_other_name": "boolean", // local variable to toggle inputs (does not exist in the request)
  "previous_company_name": "string | null",
  "previous_date_incorporated": "string",
  "previous_date_operations_started": "string",

  "alternative_address": [
    {
      "id": "number", // If you enter an id, the record is updated, if you enter NULL or do not enter the id, a new record will be generated in the database table
      "country": "string",
      "city": "string",
      "state_province": "string",
      "address_1": "string",
      "address_2": "string",
      "postal_code": "string"
      // "is_main": "boolean", // local variable to toggle inputs (does not exist in the request)
    }
  ], // transfer agent section company information modal

  "company_phone_number": "string | null", // transfer agent section company information modal
  "company_country_incorporated": "string", // transfer agent section company information modal
  "company_state_incorporated": "string", // transfer agent section company information modal
  "tax_identification_number": "string | null", // transfer agent section company information modal
  "isin_number": "string | null", // transfer agent section company information modal
  "cusip_number": "string | null", // transfer agent section company information modal
  "private_company_stock_symbol": "string", // transfer agent section company information modal

  "social_medias": {
    "company_linkedin": "string | null",
    "company_twitter": "string | null",
    "company_facebook": "string | null",
    "company_web_site": "string | null",
    "company_google": "string | null" // Is not being displayed (no longer used)
  },
  "operation": {
    "registered_in_state_operated": "boolean",
    "required_registration_in_county_municipality": "boolean",
    "company_registered": "string",
    "merged_with_another_company": "boolean",
    "non_surviving_merged_company_name": "string",
    "bankruptcy_history": "boolean",
    "affiliated_with_another_business_entity": "boolean",
    "controlling_owners_control_other_companies": "boolean",
    "common_subsidiary_of_another_entity": "boolean",
    "has_subsidiaries": "boolean",
    "subsidiaries_list": "string",
    "necessary_permits_for_business_operation": "string",
    "permit_issuing_level": "boolean | null",
    "have_permits": "boolean | null"
  }
}
```

</details>

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Information > Details**
![legal-section--company-information--details--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/91a9de5d-4096-41ad-9168-b853281ec20a)

**Transfer Agent > Company Information > Details**
![legal-section--company-information--documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/d0b1ff78-b36c-4b65-aea0-0e04d9072772)

| **Label**                                                                                     | **Variable**                       | **Observations**                                           | **Regulation** |
| --------------------------------------------------------------------------------------------- | ---------------------------------- | ---------------------------------------------------------- | -------------- |
| First Name                                                                                    | `first_contact_first_name`         | -                                                          | **RegA+**      |
| Middle Name                                                                                   | `first_contact_middle_name`        | -                                                          | **RegA+**      |
| Last Name                                                                                     | `first_contact_last_name`          | -                                                          | **RegA+**      |
| Email Address                                                                                 | `first_contact_email`              | -                                                          | **RegA+**      |
| Mobile Number                                                                                 | `first_contact_mobile`             | -                                                          | **RegA+**      |
| Position                                                                                      | `first_contact_position`           | -                                                          | **RegA+**      |
| Is this the same person who will be the point of contact for the SEC?                         | `same_person_for_sec`              | Options: `Yes` or `No`                                     | **RegA+**      |
| First Name                                                                                    | `second_contact_first_name`        | If `same_person_for_sec` is false                          | **RegA+**      |
| Middle Name                                                                                   | `second_contact_middle_name`       | If `same_person_for_sec` is false                          | **RegA+**      |
| Last Name                                                                                     | `second_contact_last_name`         | If `same_person_for_sec` is false                          | **RegA+**      |
| Email Address                                                                                 | `second_contact_email`             | If `same_person_for_sec` is false                          | **RegA+**      |
| Mobile Number                                                                                 | `second_contact_mobile`            | If `same_person_for_sec` is false                          | **RegA+**      |
| Position                                                                                      | `second_contact_position`          | If `same_person_for_sec` is false                          | **RegA+**      |
| Is there any additional person at the company who should receive communications from the SEC? | `additional_person_for_sec`        | Options: `Yes` or `No`                                     | **RegA+**      |
| First Name                                                                                    | `third_contact_first_name`         | if `additional_person_for_sec` true                        | **RegA+**      |
| Middle Name                                                                                   | `third_contact_middle_name`        | if `additional_person_for_sec` true                        | **RegA+**      |
| Last Name                                                                                     | `third_contact_last_name`          | if `additional_person_for_sec` true                        | **RegA+**      |
| Email Address                                                                                 | `third_contact_email`              | if `additional_person_for_sec` true                        | **RegA+**      |
| Mobile Number                                                                                 | `third_contact_mobile`             | if `additional_person_for_sec` true                        | **RegA+**      |
| Position                                                                                      | `third_contact_position`           | if `additional_person_for_sec` true                        | **RegA+**      |
| Legal Entity                                                                                  | `legal_entity`                     | -                                                          | **RegA+**      |
| Company Name                                                                                  | `company_name`                     | -                                                          | **RegA+**      |
| Fictitious name, or doing business as name (DBA)                                              | `fictitious_name`                  | -                                                          | **RegA+**      |
| Company Type                                                                                  | `company_type`                     | -                                                          | **RegA+**      |
| Company Sector                                                                                | `company_sector`                   | -                                                          | **RegA+**      |
| Company's Website URL                                                                         | `company_web_site`                 | -                                                          | **RegA+**      |
| Federal EIN                                                                                   | `federal_EIN`                      | -                                                          | **RegA+**      |
| Country                                                                                       | `company_country`                  | -                                                          | **RegA+**      |
| State/Province                                                                                | `company_state`                    | -                                                          | **RegA+**      |
| City                                                                                          | `company_city`                     | -                                                          | **RegA+**      |
| Address 1                                                                                     | `company_address_1`                | -                                                          | **RegA+**      |
| Address 2                                                                                     | `company_address_2`                | -                                                          | **RegA+**      |
| Zip/Postal Code                                                                               | `company_postal_code`              | -                                                          | **RegA+**      |
| Timezone                                                                                      | `time_zone`                        | -                                                          | **RegA+**      |
| Date Incorporated                                                                             | `date_incorporated`                | -                                                          | **RegA+**      |
| Date Operations Started                                                                       | `date_operations_started`          | -                                                          | **RegA+**      |
| Has the company ever operated as a different entity or under a different name?                | `has_operated_with_other_name`     | Options: `Yes` or `No`                                     | **RegA+**      |
| Previous Name                                                                                 | `previous_company_name`            | If `has_operated_with_other_name` is true                  | **RegA+**      |
| Date Incorporated                                                                             | `previous_date_incorporated`       | If `has_operated_with_other_name` is true                  | **RegA+**      |
| Date Operations Started                                                                       | `previous_date_operations_started` | If `has_operated_with_other_name` is true                  | **RegA+**      |
| Company Phone Number                                                                          | `company_phone_number`             | This inputs existis only in "transfer agent section" modal | **RegA+**      |
| Country Incorporated                                                                          | `company_country_incorporated:`    | This inputs existis only in "transfer agent section" modal | **RegA+**      |
| State Incorporated                                                                            | `company_state_incorporated`       | This inputs existis only in "transfer agent section" modal | **RegA+**      |
| Tax Identification Number                                                                     | `tax_identification_number`        | This inputs existis only in "transfer agent section" modal | **RegA+**      |
| ISIN Number                                                                                   | `isin_number`                      | This inputs existis only in "transfer agent section" modal | **RegA+**      |
| CUSIP Number                                                                                  | `cusip_number`                     | This inputs existis only in "transfer agent section" modal | **RegA+**      |
| Private Company Stock Symbol                                                                  | `private_company_stock_symbol`     | This inputs existis only in "transfer agent section" modal | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Social Media (Tab) // Media and Address

> **Note**:
>
> _In regulatory we are using only 1 request, "Details", the other requests "Media and Address" and "Operation" are no longer used here._

<details>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/social-address/${listingId}
```

#### **Payload**:

```json
{
  "company_linkedin": "string | null",
  "company_twitter": "string | null",
  "company_facebook": "string | null",
  "company_web_site": "string | null",
  "company_google": "string | null" // Is not being displayed (no longer used)
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/add-social-media/${listingId}
```

#### **Payload**:

```json
{
  "company_linkedin": "string | null",
  "company_twitter": "string | null",
  "company_facebook": "string | null",
  "company_web_site": "string | null",
  "company_google": "string | null" // Is not being displayed (no longer used)
}
```

</details>

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Information > Social Media**

![legal-section--company-information--social-media--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/3d9268da-7e30-47d8-bdb9-0ccf6b547f12)

| **Label**   | **Variable**       | **Observations** | **Regulation**          |
| ----------- | ------------------ | ---------------- | ----------------------- |
| LinkedIn    | `company_linkedin` | -                | **RegA+** and **RegCF** |
| Twitter     | `company_twitter`  | -                | **RegA+** and **RegCF** |
| Facebook    | `company_facebook` | -                | **RegA+** and **RegCF** |
| Google      | `company_google`   | -                | **RegA+** and **RegCF** |
| Company Web | `company_web_site` | -                | **RegA+** and **RegCF** |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Operation (Tab)

> **Note**:
>
> _In regulatory we are using only 1 request, "Details", the other requests "Media and Address" and "Operation" are no longer used here._

<details>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/operation/${listingId}
```

#### **Payload**:

```json
{
  "registered_in_state_operated": "boolean",
  "required_registration_in_county_municipality": "boolean",
  "company_registered": "string",
  "merged_with_another_company": "boolean",
  "non_surviving_merged_company_name": "string",
  "bankruptcy_history": "boolean",
  "affiliated_with_another_business_entity": "boolean",
  "controlling_owners_control_other_companies": "boolean",
  "common_subsidiary_of_another_entity": "boolean",
  "has_subsidiaries": "boolean",
  "subsidiaries_list": "string",
  "necessary_permits_for_business_operation": "string",
  "permit_issuing_level": "boolean | null",
  "have_permits": "boolean | null"
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/operation/${listingId}
```

#### **Payload**:

```json
{
  "registered_in_state_operated": "boolean",
  "required_registration_in_county_municipality": "boolean",
  "company_registered": "string",
  "merged_with_another_company": "boolean",
  "non_surviving_merged_company_name": "string",
  "bankruptcy_history": "boolean",
  "affiliated_with_another_business_entity": "boolean",
  "controlling_owners_control_other_companies": "boolean",
  "common_subsidiary_of_another_entity": "boolean",
  "has_subsidiaries": "boolean",
  "subsidiaries_list": "string",
  "necessary_permits_for_business_operation": "string",
  "permit_issuing_level": "boolean | null",
  "have_permits": "boolean | null"
}
```

</details>

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Information > Operation**

![legal-section--company-information--operation--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/71ff93f9-23b7-4203-a6ca-cdbd2ff20455)

| **Label**                                                                                                 | **Variable**                                   | **Observations**                                          | **Regulation** |
| --------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | --------------------------------------------------------- | -------------- |
| Are you registered to do business in the state(s) in which you are operating (if not incorporated there)? | `registered_in_state_operated`                 | Options: `Yes` or `No`                                    | **RegA+**      |
| Are you required to be registered in your county or municipality?                                         | `required_registration_in_county_municipality` | Options: `Yes` or `No`                                    | **RegA+**      |
| Is the company so registered?                                                                             | `company_registered`                           | If `required_registration_in_county_municipality` is true | **RegA+**      |
| Has the company ever merged with, or been merged into another company?                                    | `merged_with_another_company`                  | Options: `Yes` or `No`                                    | **RegA+**      |
| Give full name of the non-surviving company that was merged                                               | `non_surviving_merged_company_name`            | If `merged_with_another_company` is true                  | **RegA+**      |
| Has the company ever been through bankruptcy?                                                             | `bankruptcy_history`                           | Options: `Yes` or `No`                                    | **RegA+**      |
| Is the company affiliated with another business entity?                                                   | `affiliated_with_another_business_entity`      | Options: `Yes` or `No`                                    | **RegA+**      |
| Do the controlling owners also control other companies?                                                   | `controlling_owners_control_other_companies`   | Options: `Yes` or `No`                                    | **RegA+**      |
| Is the company a common subsidiary of another entity?                                                     | `common_subsidiary_of_another_entity`          | Options: `Yes` or `No`                                    | **RegA+**      |
| Does the company have any subsidiaries?                                                                   | has_subsidiaries`                              | Options: `Yes` or `No`                                    | **RegA+**      |
| If so, please list them                                                                                   | `subsidiaries_list`                            | If `has_subsidiaries` is true                             | **RegA+**      |
| Which permits are necessary to operate your business and receive revenues?                                | `necessary_permits_for_business_operation`     | -                                                         | **RegA+**      |
| Are the permits issued at the federal, state, or local level?                                             | `permit_issuing_level`                         | Options: `Yes`, `No` or `Not Applicable`                  | **RegA+**      |
| Do you have those permits?                                                                                | `have_permits`                                 | Options: `Yes`, `No` or `Not Applicable`                  | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### CapTable Overview (Tab)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/cap-table/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "total_invested": [
      {
        "currency": "string",
        "currency_symbol": "string",
        "amount": "number"
      }
    ], // I didn't find any use
    "total_shares": "number",
    "total_options": "number",
    "total_warrants": "number",
    "total_invested_amount": "number",
    "number_holders": "number", // I didn't find any use
    "average_investment": "number", // I didn't find any use
    "total_loans": "string",
    "total_debentures": "string",
    "total_crowdsafe": "string",
    "total_notes": "string",
    "total_capital_raised": "string" // I didn't find any use
  }
}
```

#### **POST**:

`There is no POST`

</details>

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Information > CapTable Overview**

![legal-section--company-information--captable-overview--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/75de4fe8-269c-4bf9-8e99-6d4719eb187b)

| **Label**                  | **Variable**            | **Observations** | **Regulation** |
| -------------------------- | ----------------------- | ---------------- | -------------- |
| Total Capital Raised (USD) | `total_invested_amount` | -                | **RegA+**      |
| Total Shares               | `total_shares`          | -                | **RegA+**      |
| Total Options              | `total_options`         | -                | **RegA+**      |
| Total Warrants             | `total_warrants`        | -                | **RegA+**      |
| Total Notes (USD)          | `total_notes`           | -                | **RegA+**      |
| Total Loans (USD)          | `total_loans`           | -                | **RegA+**      |
| Total Debentures (USD)     | `total_debentures`      | -                | **RegA+**      |
| Total CrowdSafe (USD)      | `total_crowdsafe`       | -                | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Documents (Tab)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

`Under development`

#### **POST**:

`Under development`

</details>

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Information > Documents**

![legal-section--company-information--documents--rega](https://github.com/koreconx/app.koreconx.com/assets/113906987/ee214a71-135d-4213-849b-45ec9ecba645)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                            | **Upload String**         | **Observations** | **Regulation**          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------- | ---------------- | ----------------------- |
| Company’s Certificate/Articles of Incorporation (and all prior versions of such document)                                                                            | `ci.certificate`          | -                | **RegA+** and **RegCF** |
| Company’s Bylaws                                                                                                                                                     | `ci.company_bylaws`       | -                | **RegA+** and **RegCF** |
| If an LLC, Company's Operating Agreement (and all prior versions of such document)                                                                                   | `ci.operating_agreement`  | -                | **RegA+** and **RegCF** |
| All written resolutions of the Board of Directors, minutes of all meetings of the Board of Directors and shareholders and all written consents in lieu of a meeting. | `ci.written_resolutions`  | -                | **RegA+** and **RegCF** |
| Advisor agreements, if you have any                                                                                                                                  | `ci.advisor_agreements`   | -                | **RegA+**               |
| State registration to do business                                                                                                                                    | `ci.state_registration`   | -                | **RegA+** and **RegCF** |
| County or municipality registration to do business                                                                                                                   | `ci.country_registration` | -                | **RegA+** and **RegCF** |
| Receipt showing registration of your website URL in your name                                                                                                        | `ci.receipt_website_url`  | -                | **RegA+** and **RegCF** |
| “Doing Business As” (DBA) registrations in all states where DBA used State registration to do business                                                               | `ci.dba_registrations`    | -                | **RegA+** and **RegCF** |
| Any documentation relating to previous mergers, reorganizations, and the like                                                                                        | `ci.doc_mergers`          | -                | **RegA+** and **RegCF** |
| Permits required to operate or receive revenue                                                                                                                       | `ci.permits_required`     | -                | **RegCF**               |

</details>

---

## Business and Operation (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/busines-operations/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "number",
    "business": {
      "business_overview": "string",
      "products_and_services": "string",
      "has_more_than_one_products_services": "boolean",
      "product_service_list_by_importance": "string | null",
      "anyone_with_more_than_half_revenue": "boolean | null",
      "anticipated_business_plan": "boolean",
      "anticipated_business_description": "string",
      "company_received_external_validation": "boolean",
      "external_validation_description": "string",
      "company_in_accelerator_program": "boolean",
      "primary_product_or_service": "string",
      "has_other_products_or_services": "boolean",
      "other_products_or_services": "string",
      "is_company_startup": "boolean",
      "startup_mvp": "string",

      // RegCF
      "profitability_milestones_description": "string"
    },
    "products": {
      "any_new_products_announced": "boolean",
      "status_description": "string",
      "plant_equipment_or_software": "string",
      "how_deliver_to_customers": "string",
      "market": "string",
      "market_size": "string",
      "market_address_plan": "string",
      "how_advertise_to_customers": "string",
      "competition_list": "string",
      "product_distinguition_from_competitors": "string"
    },
    "market": {
      // RegA
      "price_or_quality_differ": "string",
      "spent_on_rd": "string",
      "customers": "string",
      "rely_only_few_customers": "boolean",
      "top_five_customers": "string",
      "who_supplies_the_company": "string",
      "any_individual_supplier": "boolean",
      "top_three_suppliers": "string",
      "perfomance_measure": "string",
      "management_have_key_performance_indicators": "boolean",
      "key_performance_indicators": "string",
      "significant_property": "string",

      // RegCF
      "exec_director_business_agreements": "boolean",
      "material_agreements_or_contracts": "boolean",
      "unusual_business_agreements": "boolean | null",
      "company_loaned_money": "boolean",
      "directors_loaned_funds": "boolean",
      "critical_contracts": "boolean",
      "insurance_policies": "boolean",
      "coverage_for_insurance": "string | null",
      "company_party_to_lawsuit": "boolean",
      "competition_overview": "string",
      "market_overview_and_pipeline": "string",
      "company_milestones": "string",
      "customer_acquisition_strategy": "string",
      "company_competition": "string"
    },
    "operation": {
      "lease_premise": "boolean",
      "lease_first_name": "string",
      "lease_last_name": "string",
      "lease_email": "string",
      "lease_phone": "string",

      //RegA+
      "have_insurance": "boolean",
      "have_contract_agreements": "boolean",
      "agreement_beyond_ordinary_course": "boolean",
      "dealings_with_related_persons": "boolean",
      "company_lease_premises": "boolean",
      "company_buy_any_supplies": "boolean",
      "transactions_description": "string null",
      "company_involved_in_any_lawsuits": "boolean",
      "has_the_company_previosly_involved_lawsuits": "boolean",

      // RegCF
      "product_service_differentiation": "string",
      "owned_or_leased_property_equipment": "string",
      "raw_materials_supplier": "string",
      "individual_supplier_expenses": "boolean",
      "top_three_suppliers": "string",
      "customer_list": "string",
      "few_customers_reliance": "boolean",
      "top_five_customers": "string | null",
      "performance_measures_description": "string"
    },
    "account_id": "number",
    "documents_1": "null",
    "documents_2": "null"
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/busines-operations
```

#### **Payload**:

```json
{
  "tbllisting_id": "number",
  "business": {
    "business_overview": "string",
    "products_and_services": "string",
    "has_more_than_one_products_services": "boolean",
    "product_service_list_by_importance": "string | null",
    "anyone_with_more_than_half_revenue": "boolean | null",
    "anticipated_business_plan": "boolean",
    "anticipated_business_description": "string",
    "company_received_external_validation": "boolean",
    "external_validation_description": "string",
    "company_in_accelerator_program": "boolean",
    "primary_product_or_service": "string",
    "has_other_products_or_services": "boolean",
    "other_products_or_services": "string",
    "is_company_startup": "boolean",
    "startup_mvp": "string",

    // RegCF
    "profitability_milestones_description": "string"
  },
  "products": {
    "any_new_products_announced": "boolean",
    "status_description": "string",
    "plant_equipment_or_software": "string",
    "how_deliver_to_customers": "string",
    "market": "string",
    "market_size": "string",
    "market_address_plan": "string",
    "how_advertise_to_customers": "string",
    "competition_list": "string",
    "product_distinguition_from_competitors": "string"
  },
  "plans": {
    "???": "???"
  },
  "market": {
    // RegA
    "price_or_quality_differ": "string",
    "spent_on_rd": "string",
    "customers": "string",
    "rely_only_few_customers": "boolean",
    "top_five_customers": "string",
    "who_supplies_the_company": "string",
    "any_individual_supplier": "boolean",
    "top_three_suppliers": "string",
    "perfomance_measure": "string",
    "management_have_key_performance_indicators": "boolean",
    "key_performance_indicators": "string",
    "significant_property": "string",

    // RegCF
    "exec_director_business_agreements": "boolean",
    "material_agreements_or_contracts": "boolean",
    "unusual_business_agreements": "boolean | null",
    "company_loaned_money": "boolean",
    "directors_loaned_funds": "boolean",
    "critical_contracts": "boolean",
    "insurance_policies": "boolean",
    "coverage_for_insurance": "string | null",
    "company_party_to_lawsuit": "boolean",
    "competition_overview": "string",
    "market_overview_and_pipeline": "string",
    "company_milestones": "string",
    "customer_acquisition_strategy": "string",
    "company_competition": "string"
  },
  "operation": {
    "lease_premise": "boolean",
    "lease_first_name": "string",
    "lease_last_name": "string",
    "lease_email": "string",
    "lease_phone": "string",

    //RegA+
    "have_insurance": "boolean",
    "have_contract_agreements": "boolean",
    "agreement_beyond_ordinary_course": "boolean",
    "dealings_with_related_persons": "boolean",
    "company_lease_premises": "boolean",
    "company_buy_any_supplies": "boolean",
    "transactions_description": "string null",
    "company_involved_in_any_lawsuits": "boolean",
    "has_the_company_previosly_involved_lawsuits": "boolean",

    // RegCF
    "product_service_differentiation": "string",
    "owned_or_leased_property_equipment": "string",
    "raw_materials_supplier": "string",
    "individual_supplier_expenses": "boolean",
    "top_three_suppliers": "string",
    "customer_list": "string",
    "few_customers_reliance": "boolean",
    "top_five_customers": "string | null",
    "performance_measures_description": "string"
  }
}
```

</details>

### Business(Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business and Operation > Business**
![legal-section--business-and-operation--business--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/ca0eee38-972c-46ec-b69b-e6e1a06b7412)

| **Label**                                                                                             | **Variable**                           | **Observations**                                  | **Regulation** |
| ----------------------------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------- | -------------- |
| Please give a general overview of your business                                                       | `business_overview`                    | -                                                 | **RegA+**      |
| Please write your products or services, or link to a list of products and services                    | `products_and_services`                | -                                                 | **RegA+**      |
| Do you have more than one primary product or service (or type of product or service)?                 | `has_more_than_one_products_services`  | Options:`Yes`or`No`                               | **RegA+**      |
| Please list each product or service (or type) by importance                                           | `product_service_list_by_importance`   | If `has_more_than_one_products_services` is true  | **RegA+**      |
| Does any one of these account for more than 50% of your revenues, if you have revenues?               | `anyone_with_more_than_half_revenue`   | Options:`Yes`or`No`                               | **RegA+**      |
| Do you have anticipated business plans and strategies?                                                | `anticipated_business_plan`            | Options:`Yes`or`No`                               | **RegA+**      |
| Please describe your anticipated business plans and strategies, or provide your formal Business Plan: | `anticipated_business_description`     | If `anticipated_business_plan` is true            | **RegA+**      |
| Has the company received any external validation?                                                     | `company_received_external_validation` | Options:`Yes`or`No`                               | **RegA+**      |
| Please provide information about external validation                                                  | `external_validation_description`      | If `company_received_external_validation` is true | **RegA+**      |
| Did the company participate in an incubator or accelerator program?                                   | `company_in_accelerator_program`       | Options:`Yes`or`No`                               | **RegA+**      |
| What is your primary product or service?                                                              | `primary_product_or_service`           | -                                                 | **RegA+**      |
| Do you have other products or services?                                                               | `has_other_products_or_services`       | Options:`Yes`or`No`                               | **RegA+**      |
| Please describe them                                                                                  | `other_products_or_services`           | If `has_other_products_or_services` is true       | **RegA+**      |
| Is your company a startup?                                                                            | `is_company_startup`                   | Options:`Yes`or`No`                               | **RegA+**      |
| Please define your MVP                                                                                | `startup_mvp`                          | If `is_company_startup` is true                   | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                             | **Upload String**        | **Observations**                                  | **Regulation** |
| ----------------------------------------------------------------------------------------------------- | ------------------------ | ------------------------------------------------- | -------------- |
| Please describe your anticipated business plans and strategies, or provide your formal Business Plan: | `bo.business_plan`       | If `anticipated_business_plan` is true            | **RegA+**      |
| Please provide information about external validation                                                  | `bo.external_validation` | If `company_received_external_validation` is true | **RegA+**      |

</details>

### Products (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business and Operation > Products**
![legal-section--business-and-operation--products-rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/c1d75328-1282-40cb-b05c-201c5baa7bcf)

| **Label**                                                                         | **Variable**                             | **Observations**                         | **Regulation** |
| --------------------------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------- | -------------- |
| Do you have any new products or services that you have announced?                 | `any_new_products_announced`             | Options:`Yes`or`No`                      | **RegA+**      |
| What is the status of that product or service?                                    | `status_description`                     | if `any_new_products_announced` is false | **RegA+**      |
| What plant, equipment or software do you need to produce your service or product? | `plant_equipment_or_software`            | -                                        | **RegA+**      |
| How do you deliver your product or service to your customers?                     | `how_deliver_to_customers`               | -                                        | **RegA+**      |
| What is the market for your product or service?                                   | `market`                                 | -                                        | **RegA+**      |
| How big is this market and how might it change in the future?                     | `market_size`                            | -                                        | **RegA+**      |
| How do you plan to address this market?                                           | `market_address_plan`                    | -                                        | **RegA+**      |
| How will you market or advertise your product or service?                         | `how_advertise_to_customers`             | -                                        | **RegA+**      |
| Who is your competition?                                                          | `competition_list`                       | -                                        | **RegA+**      |
| How do you distinguish your product or service from that of your competitors?     | `product_distinguition_from_competitors` | -                                        | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Market (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business and Operation > Market**
![legal-section--business-and-operation--market-rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/ce0cc243-a78d-4e98-aacd-a948b4f9fe99)

| **Label**                                                                                                   | **Variable**                                 | **Observations**                                                   | **Regulation** |
| ----------------------------------------------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------------------------ | -------------- |
| How does your price or quality or functionality differ?                                                     | `price_or_quality_differ`                    | -                                                                  | **RegA+**      |
| How much have you spent on R&D in the last two years?                                                       | `spent_on_rd`                                | -                                                                  | **RegA+**      |
| Who are your customers?                                                                                     | `customers`                                  | -                                                                  | **RegA+**      |
| Do you rely on only a few customers?                                                                        | `rely_only_few_customers`                    | Options:`Yes`or`No`                                                | **RegA+**      |
| Please list your top five customers (not necessary if you are a retailer or wholesaler)                     | `top_five_customers`                         | If `rely_only_few_customers` is true                               | **RegA+**      |
| Who supplies the company's raw materials and/or manufactures your product?                                  | `who_supplies_the_company`                   | -                                                                  | **RegA+**      |
| Do any individual supplier account for more than 5% of your expenses?                                       | `any_individual_supplier`                    | Options:`Yes`or`No`                                                | **RegA+**      |
| Please list your top three suppliers                                                                        | `top_three_suppliers`                        | If `any_individual_supplier` is true                               | **RegA+**      |
| How do you measure your performance?                                                                        | `perfomance_measure`                         | -                                                                  | **RegA+**      |
| Does management have “Key Performance Indicators”?                                                          | `management_have_key_performance_indicators` | Options:`Yes`or`No`                                                | **RegA+**      |
| Please state what these are and how they have changed over the last two fiscal years (or since inception)   | `key_performance_indicators`                 | If `management_have_key_performance_indicators` is true            | **RegA+**      |
| What significant property (intellectual or physical), plant and major equipment do you own or lease?        | `significant_property`                       | -                                                                  | **RegA+**      |
| Has the company entered into any business agreements with its executive officers or directors?              | `exec_director_business_agreements`          | Options:`Yes`or`No`                                                | **RegCF**      |
| Have you entered into any material agreements or contracts?                                                 | `material_agreements_or_contracts`           | Options:`Yes`or`No`                                                | **RegCF**      |
| These are agreements that are beyond the ordinary course of business (e.g., an exclusive output agreement)? | `unusual_business_agreements`                | If `material_agreements_or_contracts` is true, Options:`Yes`or`No` | **RegCF**      |
| Has the company loaned any money to its executive officers or directors?                                    | `company_loaned_money`                       | Options:`Yes`or`No`                                                | **RegCF**      |
| Likewise, have any executive officers or directors’ loan funds to the company?                              | `directors_loaned_funds`                     | Options:`Yes`or`No`                                                | **RegCF**      |
| Has the company entered into any significant contracts that without which the business would be harmed?     | `critical_contracts`                         | Options:`Yes`or`No`                                                | **RegCF**      |
| Does the company maintain any insurance policies?                                                           | `insurance_policies`                         | Options:`Yes`or`No`                                                | **RegCF**      |
| What is the coverage for those policies?                                                                    | `coverage_for_insurance`                     | If `insurance_policies` is true                                    | **RegCF**      |
| Has the company ever been party to a lawsuit?                                                               | `company_party_to_lawsuit`                   | Options:`Yes`or`No`                                                | **RegCF**      |
| Describe competition overview, competitive advantage, and barriers to entry.                                | `competition_overview`                       |                                                                    | **RegCF**      |
| Describe market overview and customer pipeline.                                                             | `market_overview_and_pipeline`               |                                                                    | **RegCF**      |
| What are company highlights/milestones reached?                                                             | `company_milestones`                         |                                                                    | **RegCF**      |
| What is the company’s customer acquisition or go-to-market strategy? Explain                                | `customer_acquisition_strategy`              |                                                                    | **RegCF**      |
| Who is your competition?                                                                                    | `company_competition`                        |                                                                    | **RegCF**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Operation (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business and Operation > Operation**
![legal-section--business-and-operation--operation-rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/2f92a548-f941-49cf-a5b1-37093b451e83)

| **Label**                                                                                                                                                                                             | **Variable**                                  | **Observations**                      | **Regulation**          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------- | ------------------------------------- | ----------------------- |
| Do you own premises, or have a lease for premises?                                                                                                                                                    | `lease_premise`                               | Options:`Yes`or`No`                   | **RegA+** and **RegCF** |
| First Name                                                                                                                                                                                            | `lease_first_name`                            | If `lease_premise` is true            | **RegA+** and **RegCF** |
| Last Name                                                                                                                                                                                             | `lease_last_name`                             | If `lease_premise` is true            | **RegA+** and **RegCF** |
| Email Address                                                                                                                                                                                         | `lease_email`                                 | If `lease_premise` is true            | **RegA+** and **RegCF** |
| Phone Number                                                                                                                                                                                          | `lease_phone`                                 | If `lease_premise` is true            | **RegA+** and **RegCF** |
| Do you have any kind of insurance? This might include property insurance, liability insurance, Directors & Officers insurance, and insurance covering important officers of the Company.              | `have_insurance`                              | Options:`Yes`or`No`                   | **RegA+**               |
| Have you entered into any material agreements or contracts?                                                                                                                                           | `have_contract_agreements`                    | Options:`Yes`or`No`                   | **RegA+**               |
| These are agreements that are beyond the ordinary course of business (e.g., an exclusive output agreement)?                                                                                           | `agreement_beyond_ordinary_course`            | Options:`Yes`or`No`                   | **RegA+**               |
| Does the Company have any dealings with “related persons?” Related persons include Covered Persons and Significant Employees (both defined below), shareholders and relatives of any of these people. | `dealings_with_related_persons`               | Options:`Yes`or`No`                   | **RegA+**               |
| Does the company lease premises from someone who is associated with the company or a relative of such a person?                                                                                       | `company_lease_premises`                      | Options:`Yes`or`No`                   | **RegA+**               |
| Does the Company buy any of its supplies or raw materials from such a person?                                                                                                                         | `company_buy_any_supplies`                    | Options:`Yes`or`No`                   | **RegA+**               |
| Describe any such transactions that have occurred within the last two years                                                                                                                           | `transactions_description`                    | If `company_buy_any_supplies` is true | **RegA+**               |
| Is the company currently involved in any lawsuit, either as the plaintiff or the defendant?                                                                                                           | `company_involved_in_any_lawsuits`            | Options:`Yes`or`No`                   | **RegA+**               |
| Has the company previously been involved in a lawsuit?                                                                                                                                                | `has_the_company_previosly_involved_lawsuits` | Options:`Yes`or`No`                   | **RegA+**               |
| How do you distinguish your product or service from that of your competitors?                                                                                                                         | `product_service_differentiation`             | -                                     | **RegCF**               |
| What significant property (intellectual or physical), plant and major equipment do you own or lease?                                                                                                  | `owned_or_leased_property_equipment`          | -                                     | **RegCF**               |
| Who supplies the company's raw materials and/or manufactures your product?                                                                                                                            | `raw_materials_supplier`                      | -                                     | **RegCF**               |
| Do any individual suppliers account for more than 5% of your expenses?                                                                                                                                | `individual_supplier_expenses`                | Options:`Yes`or`No`                   | **RegCF**               |
| Please list your top three suppliers                                                                                                                                                                  | `top_three_suppliers`                         | -                                     | **RegCF**               |
| Who are your customers?                                                                                                                                                                               | `customer_list`                               | -                                     | **RegCF**               |
| Do you rely on only a few customers?                                                                                                                                                                  | `few_customers_reliance`                      | Options:`Yes`or`No`                   | **RegCF**               |
| Please list your top five customers (not necessary if you are a retailer)                                                                                                                             | `top_five_customers`                          | If `few_customers_reliance` is true   | **RegCF**               |
| Give a description of the performance measures and how those measures have changed over time.                                                                                                         | `performance_measures_description`            | -                                     | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                   | **Upload String**                   | **Observations**                                        | **Regulation** |
| --------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------- | -------------- |
| Lease Document                                                              | `bo.lease_document`                 | -                                                       | **RegA+**      |
| Insurance Certificate Documents                                             | `bo.insurance_certificates`         | If`have_insurance` is true                              | **RegA+**      |
| Please provide a copy of the complaint and judgment/settlement information. | `bo.complaint_judgment_information` | If`has_the_company_previosly_involved_lawsuits` is true | **RegA+**      |

</details>

### Documents 1 (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business and Operation > Documents 1**
![legal-section--business-and-operation--documents-1-rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/a52fafe7-c5f4-467a-92d0-995b6d36f209)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                    | **Upload String**        | **Observations** | **Regulation**          |
| ------------------------------------------------------------ | ------------------------ | ---------------- | ----------------------- |
| Descriptions of the Company or the business                  | `bo.company`             | -                | **RegA+**               |
| Business plan, if you have one                               | `bo.plan`                | -                | **RegA+**               |
| Investor pitch deck(s), if any                               | `bo.pitch`               | -                | **RegA+**               |
| Lease(s) for physical premises                               | `bo.leases_premises`     | -                | **RegA+**               |
| Any deeds or mortgages to real property owned by the company | `bo.property_owned`      | -                | **RegA+** and **RegCF** |
| Any appraisals of any real property owned by the company     | `bo.appraisals_property` | -                | **RegA+** and **RegCF** |
| Any leases for machinery or other goods or equipment         | `bo.leases_equipment`    | -                | **RegA+** and **RegCF** |
| Any material contracts the company is a party to             | `bo.material_party`      | -                | **RegA+**               |
| Company Logo                                                 | `bo.company_logo`        | -                | **RegCF**               |

</details>

> **IMPORTANT** (remove this note as soon as they update/correct the figma layout)
>
> In the layout, "Business and Operation > Docuemnts 2" in RegCF I noticed that I had 3 file uploads "which in RegA+" were in the "Documents 1" tab,
> I asked Alice to correct this and I have already updated SparkMarket and Documentation (I reallocated the 3 last entries to the correct tab).
> All she needed to do was correct the layout.
> These are 3 inputs: `Deeds / mortgages to real property owned by the company`, `Any appraisals of any real property owned by the company` and `Any leases for machinery or other goods or equipment on which the company relies`

### Documents 2 (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business and Operation > Documents 2**
![legal-section--business-and-operation--documents-2-rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/e92aafb3-acf8-4846-8db1-8fa4a58f22ad)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                              | **Upload String**           | **Observations** | **Regulation**          |
| -------------------------------------------------------------------------------------- | --------------------------- | ---------------- | ----------------------- |
| Any contracts with Related Parties                                                     | `bo.contracts_related`      | -                | **RegA+**               |
| Complaint filing for any lawsuit the company is party to                               | `bo.complain_lawsuit`       | -                | **RegA+**               |
| Insurance certificates                                                                 | `bo.insurance_certificates` | -                | **RegA+** and **RegCF** |
| Any policy documents or declaration pages for insurance policies the company maintains | `bo.policy_documents`       | -                | **RegA+**               |
| Invoices from top three suppliers                                                      | `bo.invoices_clients`       | -                | **RegA+** and **RegCF** |
| Client list/summary of clients, if you have one                                        | `bo.client_list`            | -                | **RegA+**               |
| Invoices to top five customers                                                         | `bo.invoices_customers`     | -                | **RegA+** and **RegCF** |
| Product/service list or brochure, together with pricing                                | `bo.product_pricing_list`   | -                | **RegA+**               |
| “Mini-bios” for executive officers, directors and Significant Employees                | `bo.mini_bios`              | -                | **RegA+**               |

</details>

> **IMPORTANT**
>
> In the layout, "Business and Operation > Docuemnts 2" in RegCF I noticed that I had 3 file uploads "which in RegA+" were in the "Documents 1" tab,
> I asked Alice to correct this and I have already updated SparkMarket and Documentation (I reallocated the 3 last entries to the correct tab).
> All she needed to do was correct the layout.
> These are 3 inputs: `Deeds / mortgages to real property owned by the company`, `Any appraisals of any real property owned by the company` and `Any leases for machinery or other goods or equipment on which the company relies`

---

## People Behind the Company (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/people-behind-company/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "number",
    "categories": {
      "anyone_with_10_percent_rights_of_company": "string",
      "company_founders": "string",
      "company_executive_officers": "string",
      "company_officers_participating_in_offering": "string",
      "company_directors": "string",
      "using_promoters": "boolean",
      "promoters": "string"
    },
    "employees": {
      "officers": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "position": "string",
          "first_name": "string",
          "middle_name": "string",
          "last_name": "string",
          "email_address": "string",
          "phone_number": "string",
          "age": "string",
          "effective_date": "string",
          "social_media": [
            {
              "icon": "string",
              "name": "string",
              "value": "string"
            }
          ]
        }
      ],
      "any_significant_employees_related_with_bankrupt": "boolean",

      //RegA
      "any_bad_actor_events": "boolean",
      "has_change_management_plans": "boolean",
      "change_management_plans": "string",
      "has_employment_agreements_with_significant_employees": "boolean",
      "any_employment_agreements": "boolean",

      // RegCF
      "management_change_plans": "boolean",
      "total_employees": "string",
      "part_time_employees": "string",
      "full_time_employees": "string"
    },
    "plans": {
      "people_compensation": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "email_address": "string",
          "phone_number": "string",
          "position": "string",
          "fiscal_year": "string",
          "cash_compensation": "number",
          "other_compensation": "number",
          "total_compensation": "number",
          "capacities": "string"
        }
      ],
      "compensation_package_determination": "string",
      "executive_experience_description": "string",
      "marketing_investor_mention": "boolean",
      "officer_startup_experience": "boolean",
      "officer_experience_overview": "string",

      // RegCF
      "current_officers_compensation": "string",
      "recent_compensation_change": "boolean",
      "future_compensation_expectation": "boolean"
    },
    "education": {
      "people_education": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "degree_claimed": "string",
          "university": "string"
        }
      ],
      "employment_background_importance": "boolean",
      "people_details": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "short_bio": "string"
        }
      ]
    },
    "short_bios": {
      "people_bio": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "position": "string",
          "short_bio": "string"
        }
      ],
      "related_persons": "boolean",
      "executive_experience_early_stage_capital_raising": "boolean",
      "offering_details": "string",
      "previous_online_offerings_involvement": "boolean",
      "firm_relationship": "boolean",
      "firm_relationship_description": "string"
    },
    "additional": {
      "has_advisory_board": "boolean",
      "advisory_board": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "months_affiliated": "string",
          "phone_number": "string",
          "email": "string",
          "additional_information": "string"
        }
      ]
    }
  }
  //"users": [
  //  {
  //      "id": "number",
  //      "title": "string",
  //      "role_type": "string",
  //      "effective_date": "string | null",
  //      "first_name": "string",
  //      "middle_name": "string | null",
  //      "last_name": "string",
  //      "name": "string",
  //      "personal_mobile_number": "string",
  //      "social_media": {
  //        "linkedin": "string",
  //        "twitter":"string",
  //        "facebook":"string",
  //        "google":"string",
  //        "pinterest":"string",
  //      },
  //      "email_address": "string",
  //  },
  // ], // this data was not used in IVM/SparkMarket
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/people-behind-company
```

#### **Payload**:

```json
{
  "data": {
    "tbllisting_id": "number",
    "categories": {
      "anyone_with_10_percent_rights_of_company": "string",
      "company_founders": "string",
      "company_executive_officers": "string",
      "company_officers_participating_in_offering": "string",
      "company_directors": "string",
      "using_promoters": "boolean",
      "promoters": "string",
    },
    "employees": {
      "officers": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "position": "string",
          "first_name": "string",
          "middle_name": "string",
          "last_name": "string",
          "email_address": "string",
          "phone_number": "string",
          "age": "string",
          "effective_date": "string",
          "social_media": [
            {
            "icon": "string",
            "name": "string",
            "value": "string",
            },
          ],
        },
      ],
      "any_significant_employees_related_with_bankrupt": "boolean",

      // RegA
      "any_bad_actor_events": "boolean",
      "has_change_management_plans": "boolean",
      "change_management_plans": "string",
      "has_employment_agreements_with_significant_employees": "boolean",
      "any_employment_agreements": "boolean",

      // RegCF
      "management_change_plans": "boolean",
      "total_employees": "string",
      "part_time_employees": "string",
      "full_time_employees": "string"
    },
    "plans": {
      "people_compensation": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "email_address": "string",
          "phone_number": "string",
          "position": "string",
          "fiscal_year": "string",
          "cash_compensation": "number",
          "other_compensation": "number",
          "total_compensation": "number",
          "capacities": "string",
        },
      ],
      "compensation_package_determination": "string",
      "executive_experience_description": "string",
      "marketing_investor_mention": "boolean",
      "officer_startup_experience": "boolean",
      "officer_experience_overview": "string",

      // RegCF
      "current_officers_compensation": "string",
      "recent_compensation_change": "boolean",
      "future_compensation_expectation": "boolean"
    },
    "education": {
      "people_education": [
        {
          "id": "string" // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "degree_claimed": "string",
          "university": "string",
        },
      ],
      "employment_background_importance": "boolean",
      "people_details": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "short_bio": "string",
        },
      ],
    },
    "short_bios": {
      "people_bio": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "position": "string",
          "short_bio": "string",
        },
      ],
      "related_persons": "boolean",
      "executive_experience_early_stage_capital_raising": "boolean",
      "offering_details": "string",
      "previous_online_offerings_involvement": "boolean",
      "firm_relationship": "boolean",
      "firm_relationship_description": "string",
    },
    "additional": {
      "has_advisory_board": "boolean",
      "advisory_board": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "months_affiliated": "string",
          "phone_number": "string",
          "email": "string",
          "additional_information": "string",
        },
      ],
    },
  }
}
```

</details>

### Categories (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Categories**
![legal-section--people-behind-the-company--categories--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/9bb2bc0a-a04c-4069-a47d-22e70d68bc86)

| **Label**                                                                                                                    | **Variable**                                 | **Observations**             | **Regulation** |
| ---------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------- | ---------------------------- | -------------- |
| Anyone who is a beneficial owner of 10% or more of the company's voting securities                                           | `anyone_with_10_percent_rights_of_company`   | -                            | **RegA+**      |
| The founders of the Company                                                                                                  | `company_founders`                           | -                            | **RegA+**      |
| Your executive officers (if a corporation), general partners (if a partnership), or managing members (if a LLC)              | `company_executive_officers`                 | -                            | **RegA+**      |
| Any company officers participating in the securities offering                                                                | `company_officers_participating_in_offering` | -                            | **RegA+**      |
| Directors                                                                                                                    | `company_directors`                          | -                            | **RegA+**      |
| Is the company using any promoters or compensated solicitors ("promoters") to increase awareness of the securities offering? | `using_promoters`                            | Options: `Yes` or `No`       | **RegA+**      |
| List your promoters                                                                                                          | `promoters`                                  | If `using_promoters` is true | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Employees (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Employees**
![legal-section--people-behind-the-company--employees--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/69a03606-7eab-4676-88d9-8c4b3d58a256)

| **Label**                                                                                                                                                                                                                | **Variable**                                           | **Observations**                         | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ | ---------------------------------------- | -------------- |
| Please, include people who have been nominated as officers or directors but not yet taken office. Include the Significant Employees of the company. The SEC request all of this information (including full legal name). | `officers`                                             | -                                        | **RegA+**      |
| Are you aware whether any of the Covered Persons indicated above are subject to any "Bad Actor" disqualifying events?                                                                                                    | `any_bad_actor_events`                                 | Options: `Yes` or `No`                   | **RegA+**      |
| Have any of the executive officers, directors or Significant Employees (or anyone nominated for such positions) filed for bankruptcy or been convicted of a felony in the preceding five years?                          | `any_significant_employees_related_with_bankrupt`      | Options: `Yes` or `No`                   | **RegA+**      |
| Are there any plans to change management?                                                                                                                                                                                | `has_change_management_plans`                          | Options: `Yes` or `No`                   | **RegA+**      |
| Please describe them                                                                                                                                                                                                     | `change_management_plans`                              | If `has_change_management_plans` is true | **RegA+**      |
| Does the Company have employment agreements or non-compete agreements with any Covered Persons or Significant Employees?                                                                                                 | `has_employment_agreements_with_significant_employees` | Options: `Yes` or `No`                   | **RegA+**      |
| Do you have employment agreements with your employees (other than Significant Employees)?                                                                                                                                | `any_employment_agreements`                            | Options: `Yes` or `No`                   | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                                           | **Upload String**       | **Observations**                       | **Regulation** |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- | -------------------------------------- | -------------- |
| Please provide the Release (download here) completed and signed for each "Bad Actor". The requested information includes: Name, Address, Date of Birth, Home Phone, and Cell Phone. | `pbc.bad_actor_release` | If `any_bad_actor_events` is true      | **RegA+**      |
| Please provide a sample contract.                                                                                                                                                   | `pbc.sample_contract`   | If `any_employment_agreements` is true | **RegA+**      |

</details>

### Plans (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Plans**
![legal-section--people-behind-the-company--plans--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/4a9f823a-4f5b-470b-a6be-acf7e714d27e)

| **Label**                                                                                                                            | **Variable**                         | **Observations**                        | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | --------------------------------------- | -------------- |
| What is the compensation for officers and Significant Employees? Please provide that information below:                              | `people_compensation`                | -                                       | **RegA+**      |
| How was the compensation package determined?                                                                                         | `compensation_package_determination` | -                                       | **RegA+**      |
| Please describe any experience any of the executive officers or directors of the company may have with small businesses or start-ups | `executive_experience_description`   | -                                       | **RegA+**      |
| Is it something that you mention in your marketing materials or which investors might think is important?                            | `marketing_investor_mention`         | Options: `Yes` or `No`                  | **RegA+**      |
| Do any of your officers have prior experience with start-ups or early stage companies?                                               | `officer_startup_experience`         | Options: `Yes` or `No`                  | **RegA+**      |
| Please provide an overview of that experience.                                                                                       | `officer_experience_overview`        | If `officer_startup_experience` is true | **RegA+**      |
| What is the current compensation for officers?                                                                                       | `current_officers_compensation`      | -                                       | **RegCF**      |
| Has that compensation recently changed?                                                                                              | `recent_compensation_change`         | Options: `Yes` or `No`                  | **RegCF**      |
| Do you expect it to change in the future?                                                                                            | `future_compensation_expectation`    | Options: `Yes` or `No`                  | **RegCF**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                       | **Upload String** | **Observations**                        | **Regulation** |
| ----------------------------------------------------------------------------------------------- | ----------------- | --------------------------------------- | -------------- |
| Please complete Appendix A (donwload here) for each such person, then attach in the field below | `pbc.appendix_a`  | If `marketing_investor_mention` is true | **RegA+**      |

</details>

### Education (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Education**
![legal-section--people-behind-the-company--education--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/63a3e4b7-35a3-4f63-a6c7-35a89aed5661)

| **Label**                                                                                                                                                                                                                                         | **Variable**                       | **Observations**                              | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------- | --------------------------------------------- | -------------- |
| Is the educational background of any of the founders, officers, directors and Significant Employees important? Is it something that you mention in your marketing materials or which investors might think is important? If so, give details here | `people_education`                 | -                                             | **RegA+**      |
| Is the employment background of any of the founders, officers or directors or Significant Employees important?                                                                                                                                    | `employment_background_importance` | Options: `Yes` or `No`                        | **RegA+**      |
| Please describe                                                                                                                                                                                                                                   | `people_details`                   | If `employment_background_importance` is true | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Short Bios (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Short Bios**
![legal-section--people-behind-the-company--short-bio--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/02375352-f9cf-4929-a264-9baa6cb89da3)

| **Label**                                                                                                                                                                                              | **Variable**                                       | **Observations**                                              | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------- | ------------------------------------------------------------- | -------------- |
| Please see Exhibit 2 (download here) for an example. The SEC specifically requires bios to cover all the information set out above, as illustrated in Exhibit 2.                                       | `people_bio`                                       | -                                                             | **RegA+**      |
| Are any of the Covered Persons or Significant Employees related to each other?                                                                                                                         | `related_persons`                                  | Options: `Yes` or `No`                                        | **RegA+**      |
| Do any of the company’s executive officers or directors have experience with early stage capital raising, including investment crowdfunding or other online securities offerings with other companies? | `executive_experience_early_stage_capital_raising` | Options: `Yes` or `No`                                        | **RegA+**      |
| What was offered, what was the name of the company making the offering, and did the offering(s) succeed?                                                                                               | `offering_details`                                 | If `executive_experience_early_stage_capital_raising` is true | **RegA+**      |
| Have any of the officers of the company been involved in previous online securities offerings, whether with this Company or a different company?                                                       | `previous_online_offerings_involvement`            | Options: `Yes` or `No`                                        | **RegA+**      |
| Do you or any of your colleagues have a relationship with anyone at our Firm?                                                                                                                          | `firm_relationship`                                | Options: `Yes` or `No`                                        | **RegA+**      |
| Please describe it                                                                                                                                                                                     | `firm_relationship_description`                    | If `firm_relationship` is true                                | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Additional (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Additional**
![legal-section--people-behind-the-company--additional--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/b135837f-538e-4149-bd2d-d6e5c9009722)

| **Label**                                                                                                       | **Variable**         | **Observations**       | **Regulation** |
| --------------------------------------------------------------------------------------------------------------- | -------------------- | ---------------------- | -------------- |
| Does the company have an Advisory Board or has it appointed advisors?                                           | `has_advisory_board` | Options: `Yes` or `No` | **RegA+**      |
| Please provide their names, contact information and how long has each advisor been affiliated with the company: | `advisory_board`     | -                      | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Documents (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > People Behind the Company > Documents**
![legal-section--people-behind-the-company--documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/1eacefdb-4eff-4547-9d01-ff0536955466)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                                  | **Upload String**                     | **Observations** | **Regulation**          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------- | ----------------------- |
| Current organizational chart of the company                                                                                                                                | `pbc.org_chart`                       | -                | **RegA+**               |
| Any employment agreements with Key Employees or Control Persons                                                                                                            | `pbc.agreements_employees_cp`         | -                | **RegA+**               |
| Any non-compete agreements with Key Employees or Control Persons                                                                                                           | `pbc.non_agreements_employees_cp`     | -                | **RegA+**               |
| Any written employment policies or employee handbooks                                                                                                                      | `pbc.employment_policies_handbook`    | -                | **RegA+** and **RegCF** |
| All promotional or offering materials to be made available to investors                                                                                                    | `pbc.promotional_material`            | -                | **RegA+**               |
| Employment agreements with officers and significant employees                                                                                                              | `pbc.employment_agreements`           | -                | **RegCF**               |
| Invention assignment agreements with officers and significant employees                                                                                                    | `pbc.invention_assignment_agreements` | -                | **RegCF**               |
| Advisor agreements                                                                                                                                                         | `pbc.advisor_agreements`              | -                | **RegCF**               |
| Completed Higher Education Verification forms                                                                                                                              | `pbc.higher_education_verification`   | -                | **RegCF**               |
| Completed Prior Employment Verification forms                                                                                                                              | `pbc.prior_employment_verification`   | -                | **RegCF**               |
| Completed biographical statements for each executive officer, director, significant employees, as well as any person nominated to become and executive officer or director | `pbc.biographical_statements`         | -                | **RegCF**               |
| Completed CrowdCheck Bad Actor Affirmation and Certification form                                                                                                          | `pbc.crowdcheck_certification`        | -                | **RegCF**               |

</details>

---

## Company Ownership and Organization (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-ownership-organization/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "beneficial_ownership": {
      "ownership": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "first_name": "string",
          "last_name": "string",
          "email": "string",
          "phone": "string",
          "country": "string",
          "state": "string",
          "city": "string",
          "zip_code": "string",
          "address_1": "string",
          "address_2": "string",
          "class_title": "string",
          "shares_number": "string",
          "ownership_amount": "string",
          "onwership_acquirable_amount": "string",
          "class_percent": "string"
        }
      ],
      "included_acquirable_shares": "string"
    },
    "outstanding_securities": {
      "securities": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "offering_type": "string",
          "class_name": "string",
          "outstand_number": "string",
          "id_number": "string",
          "trade_location": "string"
        }
      ]
    },
    "additional": {
      "past_securities_issuance_approved": "boolean",
      "issuance_documented_with_agreements": "boolean",
      "issued_shares_count": "string | null",
      "max_shares_allowed": "string| null",
      "has_share_register_or_ledger": "boolean",
      "issue_physical_share_certificates": "boolean",
      "issue_digital_certificates": "boolean",
      "previous_amendment_details": "string",
      "amendment_approved_by_all": "boolean",
      "equity_incentive_plan_in_place": "boolean",
      "compensate_with_equity": "boolean",
      "held_regular_meetings": "boolean",

      // RegCF
      "prior_equity_issuances_documented": "string",
      "previous_document_amendments": "boolean",
      "debt_securities_issued": "string",
      "equity_incentive_plan": "string",
      "previous_Reg_CF_securities_issued": "boolean"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-ownership-organization
```

#### **Payload**:

```json
{
  "tbllisting_id": "string",
  "beneficial_ownership": {
    "ownership": [
      {
        "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "phone": "string",
        "country": "string",
        "state": "string",
        "city": "string",
        "zip_code": "string",
        "address_1": "string",
        "address_2": "string",
        "class_title": "string",
        "shares_number": "string",
        "ownership_amount": "string",
        "onwership_acquirable_amount": "string",
        "class_percent": "string"
      }
    ],
    "included_acquirable_shares": "string"
  },
  "outstanding_securities": {
    "securities": [
      {
        "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
        "offering_type": "string",
        "class_name": "string",
        "outstand_number": "string",
        "id_number": "string",
        "trade_location": "string"
      }
    ]
  },
  "additional": {
    "past_securities_issuance_approved": "boolean",
    "issuance_documented_with_agreements": "boolean",
    "issued_shares_count": "string| null",
    "max_shares_allowed": "string| null",
    "has_share_register_or_ledger": "boolean",
    "issue_physical_share_certificates": "boolean",
    "issue_digital_certificates": "boolean",
    "previous_amendment_details": "string",
    "amendment_approved_by_all": "boolean",
    "equity_incentive_plan_in_place": "boolean",
    "compensate_with_equity": "boolean",
    "held_regular_meetings": "boolean",

    // RegCF
    "prior_equity_issuances_documented": "string",
    "previous_document_amendments": "boolean",
    "debt_securities_issued": "string",
    "equity_incentive_plan": "string",
    "previous_Reg_CF_securities_issued": "boolean"
  }
}
```

</details>

### CapTable Overview (Tab)

Same request used in [CapTable Overview](#captable-overview-tab) from "Legal Section > Company Information > CapTable Overview"

### Beneficial Ownership (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Ownership and Organization > Beneficial Ownership**
![legal-section--company-ownership-and-organization--beneficial-ownership--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/0700f697-7e0d-4b1b-9213-b19c615872b5)

| **Label**                                                                                                                 | **Variable**                 | **Observations**             | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------------------- | ---------------------------- | -------------- |
| Please provide a beneficial ownership table in this form, covering:                                                       | `ownership`                  | -                            | **RegA+**      |
| If you included acquirable shares in the chart above, please describe the procedure and timing for such acquirable shares | `included_acquirable_shares` | If `ownership` lenght is > 0 | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Outstanding Securities (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Ownership and Organization > Outstanding Securities**
![legal-section--company-ownership-and-organization--outstanding-securities--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/24b976c6-7094-4c3d-ad0b-f0dc01673256)

| **Label**                                                               | **Variable** | **Observations** | **Regulation** |
| ----------------------------------------------------------------------- | ------------ | ---------------- | -------------- |
| Please complete this chart with respect to your outstanding securities. | `securities` | -                | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Additional (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Ownership and Organization > Additional**
![legal-section--company-ownership-and-organization--additional--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/f955322e-8b5a-4123-8d4a-5c1eee7b4507)

| **Label**                                                                                                                                                                                                                                                                                       | **Variable**                          | **Observations**       | **Regulation**          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------- | ---------------------- | ----------------------- |
| Did the Board of Directors or managing body approve past issuances of securities?                                                                                                                                                                                                               | `past_securities_issuance_approved`   | Options: `Yes` or `No` | **RegA+** and **RegCF** |
| Have you documented each issuance of ownership interest with purchase and/or option agreements?                                                                                                                                                                                                 | `issuance_documented_with_agreements` | Options: `Yes` or `No` | **RegA+**               |
| How many shares have you issued so far?                                                                                                                                                                                                                                                         | `issued_shares_count`                 | -                      | **RegA+**               |
| What is the maximum number of shares your incorporation document permits you to issue?                                                                                                                                                                                                          | `max_shares_allowed`                  | -                      | **RegA+**               |
| Does the company have a share register or ledger?                                                                                                                                                                                                                                               | `has_share_register_or_ledger`        | Options: `Yes` or `No` | **RegA+**               |
| Does the company issue share certificates in physical (paper) form?                                                                                                                                                                                                                             | `issue_physical_share_certificates`   | Options: `Yes` or `No` | **RegA+**               |
| Does the company issue digital certificates?                                                                                                                                                                                                                                                    | `issue_digital_certificates`          | Options: `Yes` or `No` | **RegA+**               |
| How the company previously amended its certificate of incorporation, partnership agreement, or operating agreement?                                                                                                                                                                             | `previous_amendment_details`          | -                      | **RegA+**               |
| Did the board, managing body, and shareholders or members approve the amendment?                                                                                                                                                                                                                | `amendment_approved_by_all`           | Options: `Yes` or `No` | **RegA+** and **RegCF** |
| Has the company instituted an equity incentive plan or granted options to anybody?                                                                                                                                                                                                              | `equity_incentive_plan_in_place`      | Options: `Yes` or `No` | **RegA+**               |
| Have you, or do you intend to compensate any vendors or service providers to the company with equity? Note, any arrangements to issue equity in return for services may present regulatory issues. If you have, or are considering issuing equity to service providers, please discuss with us. | `compensate_with_equity`              | Options: `Yes` or `No` | **RegA+**               |
| Has the company held regular board and shareholder meetings?                                                                                                                                                                                                                                    | `held_regular_meetings`               | Options: `Yes` or `No` | **RegA+**               |
| Have you documented all prior issuances of equity interests, options, or warrants in the company? Explain.                                                                                                                                                                                      | `prior_equity_issuances_documented`   | -                      | **RegCF**               |
| Has the company previously amended its certificate of incorporation, partnership agreement, or operating agreement?                                                                                                                                                                             | `previous_document_amendments`        | Options: `Yes` or `No` | **RegCF**               |
| Has the company issued any debt securities? Explain.                                                                                                                                                                                                                                            | `debt_securities_issued`              | -                      | **RegCF**               |
| Has the company instituted an equity incentive plan? Explain.                                                                                                                                                                                                                                   | `equity_incentive_plan`               | -                      | **RegCF**               |
| Has the company previously issued securities under Reg CF?                                                                                                                                                                                                                                      | `previous_Reg_CF_securities_issued`   | Options: `Yes` or `No` | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                               | **Upload String**               | **Observations**                                 | **Regulation** |
| ----------------------------------------------------------------------- | ------------------------------- | ------------------------------------------------ | -------------- |
| Please provide copies of those agreements                               | `coo.agreements`                | If `issuance_documented_with_agreements` is true | **RegA+**      |
| Please provide it                                                       | `coo.share_register`            | If `has_share_register_or_ledger` is true        | **RegA+**      |
| Please provide documentation of the plan and board approval of the plan | `coo.doc_plan_board_approval_a` | If `equity_incentive_plan_in_place` is true      | **RegA+**      |
| Please provide documentation of the plan and board approval of the plan | `coo.doc_plan_board_approval_b` | If `compensate_with_equity` is true              | **RegA+**      |
| Please provide the minutes from those meetings                          | `coo.doc_meeting_minutes`       | If `held_regular_meetings` is true               | **RegA+**      |

</details>

### Documents (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Company Ownership and Organization > Documents**
![legal-section--company-ownership-and-organization--documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/09e2cf2d-4788-4fef-b443-f7d2ad271bb2)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                      | **Upload String**                 | **Observations** | **Regulation**          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- | ---------------- | ----------------------- |
| Company capitalization table (a summary table will appear in the report)                                                                                       | `coo.capitalization_table`        | -                | **RegA+** and **RegCF** |
| Terms of all other classes of outstanding securities                                                                                                           | `coo.terms_classes`               | -                | **RegA+**               |
| Sample of all company securities currently outstanding                                                                                                         | `coo.sample_company_securities`   | -                | **RegA+**               |
| Employee equity incentive plan agreement                                                                                                                       | `coo.employee_plan`               | -                | **RegA+**               |
| Past purchase agreements and sales material for securities                                                                                                     | `coo.past_purschases_agreements`  | -                | **RegA+**               |
| Shareholders' agreements or voting trust arrangements, if any                                                                                                  | `coo.shareholders_agreements`     | -                | **RegA+**               |
| Please provide company share register or ledger, if have any in physical (paper) form                                                                          | `coo.physical_share_ledger`       | -                | **RegCF**               |
| Summary of prior capital raising (including securities, loans, grants, gifts, etc.) and any intermediaries used in any prior securities offering               | `coo.capital_raising_summary`     | -                | **RegCF**               |
| Any and all Investors’ Rights Agreement(s), Voting Agreement(s), Right of First Refusal Agreement(s) and Subscription/Purchase Agreements from prior offerings | `coo.investors_rights_agreements` | -                | **RegCF**               |
| Any and all equity incentive plan(s)                                                                                                                           | `coo.equity_incentive_plans`      | -                | **RegCF**               |
| Any and all third-party valuation(s) (e.g., 409A Valuation)                                                                                                    | `coo.third_party_valuations`      | -                | **RegCF**               |

</details>

---

## Current Offering (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/current-offering/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "shares": {
      "engaging_broker_dealer": "boolean",
      "intent_to_register": "boolean | null",
      "broker_dealer": {
        "company_name": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "phone_number": "string",
      } | "null",
      "label_securities_trading ": "boolean",
      "offering_raise_amount": "number",
      "raising_method_intent": "string",
      "share_sales_info": "string",
      "selling_shareholders_info": "string",
      "offering_perks_radio": "boolean",

      // data provided by an endpoint external to the regulatory
      // endpoint: "/api/dealroom/draft-pending/offering-details/tiers/${listing_id}"
      "tiers_list_arr": [
        {
          "id": "number",
          "tier_number": "string",
          "bonus_type": "string",
          "bonus_value": "string",
          "perks": "string[]",
          "tier_type": "string",
          "tier_specify": "string",
          "tier_value": "string",
          "tier_value_2": "string",
          "tier_custom": "string",
        },
      ], // internal data used by pinia

      "offer_open_duration": "string",
      "authorized_current_offering_radio": "boolean",
      "securities_offering_type": [
        {
          "label": "string",
          "value": "boolean",
        },
      ],
      "equity_terms_conversion": "string", // << if check 'Convertible Debt' (checkbox option)

      // RegCF
      "concurrent_raising": "boolean",
      "concurrent_raising_terms": "boolean",
      "conversion_terms": "string | null",
      "accept_oversubscriptions": "boolean",
      "oversubscription_limit": "string",
      "broker_portal_payment": "boolean",
      "broker_portal_shares": "boolean",
    },
    "proceeds": {
      "securities_pricing_or_interest_rate": "string",
      "pricing_decision_source": "boolean", // Options: ['internally', 'valuation_service']
      "pricing_decision_source_description": "string", // if check 'internally'
      "provide_report_or_link_to_report": "string", // if "valuation_service"
      "detailed_use_of_proceeds": "string",
      "proceeds_for_officers_or_affiliate_securities": "boolean",
      "debt_payment_details": "string",
      "creditors_as_company_affiliates": "boolean",
      "asset_acquisition_details": "string",

      // RegA+
      "use_of_proceeds_and_fallback_plan": "string",

      // RegCF
      "current_offering_authorized": "boolean",
    },
    "costs": {
      "services": [
        {
          "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
          "service": "string",
          "other_service": "string | null",
          "cost_value": "string",
        },
      ],
      "bd_fee_amount": "string",
      "funds_duration": "string",
      "has_plans_about_future_worths": "boolean",
      "future_worth_steps": "string",
      "second_plans_if_worths_inadequate": "string",
      "other_securities_outstanding": "boolean",
      "company_sold_securities_affiliates": "boolean",
      "preemptive_rights_present": "boolean",
      "preemptive_rights_details": "string",
      "sec_transfer_agent_records": "boolean",
      "sec_transfer_agent": {
        "name": "string",
        "first_name": "string",
        "last_name": "string",
        "email": "string",
        "phone_number": "string",
      },
      "current_and_future_burn_rate": "string",
    },
    "details": {
      "investor_status_and_llc_tax_info": "string",
      "state_law_acceptability": "boolean",
      "information_rights_disparity": "boolean",
      "jury_trial_waiver_provision": "boolean",
      "idr_regulation_a_tier2_sec_filing": "boolean",
      "state_regulatory_notice_links": "string",
      "prior_securities_offerings_closure": "boolean",
      "prior_securities_offering_details": "string",
      "prior_securities_offering_amount": "string",
      "prior_securities_offering_dates": "string",
      "prior_securities_exemption_details": "string",
      "reg_d_sec_state_filings": "boolean",
      "securities_offered_details": "string",
      "prior_capital_raising_details": "string",
      "online_capital_raise_no_broker_platform": "boolean",
      "offering_platform_details": "string",
    },
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/current-offering
```

#### **Payload**:

```json
{
  "tbllisting_id": "string",
  "shares": {
    "engaging_broker_dealer": "boolean",
    "intent_to_register": "boolean | null",
    "broker_dealer": {
      "company_name": "string",
      "first_name": "string",
      "last_name": "string",
      "email": "string",
      "phone_number": "string",
    } | "null",
    "label_securities_trading ": "boolean",
    "offering_raise_amount": "number",
    "raising_method_intent": "string",
    "share_sales_info": "string",
    "selling_shareholders_info": "string",
    "offering_perks_radio": "boolean",

    // data provided by an endpoint external to the regulatory
    // endpoint: "/api/dealroom/draft-pending/offering-details/tiers/${listing_id}"
    "tiers_list_arr": [
      {
        "id": "number",
        "tier_number": "string",
        "bonus_type": "string",
        "bonus_value": "string",
        "perks": "string[]",
        "tier_type": "string",
        "tier_specify": "string",
        "tier_value": "string"
      },
    ], // internal data used by pinia

    "offer_open_duration": "string",
    "authorized_current_offering_radio": "boolean",
    "securities_offering_type": [
      {
        "label": "string",
        "value": "boolean",
      },
    ],
    "equity_terms_conversion": "string", // << if check 'Convertible Debt' (checkbox option)

    // RegCF
    "concurrent_raising": "boolean",
    "concurrent_raising_terms": "boolean",
    "conversion_terms": "string | null",
    "accept_oversubscriptions": "boolean",
    "oversubscription_limit": "string",
    "broker_portal_payment": "boolean",
    "broker_portal_shares": "boolean",
  },
  "proceeds": {
    "securities_pricing_or_interest_rate": "string",
    "pricing_decision_source": "boolean", // Options: ['internally', 'valuation_service']
    "pricing_decision_source_description": "string", // if check 'internally'
    "provide_report_or_link_to_report": "string", // if "valuation_service"
    "detailed_use_of_proceeds": "string",
    "proceeds_for_officers_or_affiliate_securities": "boolean",
    "debt_payment_details": "string",
    "creditors_as_company_affiliates": "boolean",
    "asset_acquisition_details": "string",

    // RegA+
      "use_of_proceeds_and_fallback_plan": "string",

      // RegCF
      "current_offering_authorized": "boolean",
  },
  "costs": {
    "services": [
      {
        "id": "string", // ID generated by FE (Math.random().toString(36).substring(2, 15))
        "service": "string",
        "other_service": "string | null",
        "cost_value": "string",
      },
    ],
    "bd_fee_amount": "string",
    "funds_duration": "string",
    "has_plans_about_future_worths": "boolean",
    "future_worth_steps": "string",
    "second_plans_if_worths_inadequate": "string",
    "other_securities_outstanding": "boolean",
    "company_sold_securities_affiliates": "boolean",
    "preemptive_rights_present": "boolean",
    "preemptive_rights_details": "string",
    "sec_transfer_agent_records": "boolean",
    "sec_transfer_agent": {
      "name": "string",
      "first_name": "string",
      "last_name": "string",
      "email": "string",
      "phone_number": "string",
    },
    "current_and_future_burn_rate": "string",
  },
  "details": {
    "investor_status_and_llc_tax_info": "string",
    "state_law_acceptability": "boolean",
    "information_rights_disparity": "boolean",
    "jury_trial_waiver_provision": "boolean",
    "idr_regulation_a_tier2_sec_filing": "boolean",
    "state_regulatory_notice_links": "string",
    "prior_securities_offerings_closure": "boolean",
    "prior_securities_offering_details": "string",
    "prior_securities_offering_amount": "string",
    "prior_securities_offering_dates": "string",
    "prior_securities_exemption_details": "string",
    "reg_d_sec_state_filings": "boolean",
    "securities_offered_details": "string",
    "prior_capital_raising_details": "string",
    "online_capital_raise_no_broker_platform": "boolean",
    "offering_platform_details": "string",
  },
}
```

</details>

### Shares (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Current Offering > Shares**
![legal-section--current-offering--shares--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/76b1ba0d-83fa-464d-a1d1-5424e742e533)

| **Label**                                                                                                                                                            | **Variable**                        | **Observations**                                                                                                                                            | **Regulation**          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| Will you be engaging a Broker-Dealer to assist with the placement of securities in this offering? If yes, please provide contact information for that Broker-Dealer. | `engaging_broker_dealer`            | Options: `Yes` or `No`                                                                                                                                      | **RegA+** and **RegCF** |
| If you do not intend to use a Broker-Dealer, are you prepared to register as an issuer-dealer in any state that requires such registration?                          | `intent_to_register`                | If `engaging_broker_dealer` is false                                                                                                                        | **RegA+**               |
| Broker-Dealer Company Name                                                                                                                                           | `broker_dealer.company_name`        | If `engaging_broker_dealer` is true                                                                                                                         | **RegA+** and **RegCF** |
| First Name                                                                                                                                                           | `broker_dealer.first_name`          | If `engaging_broker_dealer` is true                                                                                                                         | **RegA+** and **RegCF** |
| Last Name                                                                                                                                                            | `broker_dealer.last_name`           | If `engaging_broker_dealer` is true                                                                                                                         | **RegA+** and **RegCF** |
| Email Address                                                                                                                                                        | `broker_dealer.email`               | If `engaging_broker_dealer` is true                                                                                                                         | **RegA+** and **RegCF** |
| Phone Number                                                                                                                                                         | `broker_dealer.phone_number`        | If `engaging_broker_dealer` is true                                                                                                                         | **RegA+** and **RegCF** |
| Do you intend to have the securities traded on a national securities exchange following your offering or be quoted over the counter?                                 | `label_securities_trading`          | Options:`Yes`or`No`                                                                                                                                         | **RegA+**               |
| How much do you intend to raise in your offering?                                                                                                                    | `offering_raise_amount`             | -                                                                                                                                                           | **RegA+** and **RegCF** |
| Do you intend to raise it all online, or will you be raising some of it offline?                                                                                     | `raising_method_intent`             | -                                                                                                                                                           | **RegA+**               |
| If both the company and existing shareholders are selling shares, give the amounts of shares that will be sold by each                                               | `share_sales_info`                  | -                                                                                                                                                           | **RegA+**               |
| Identify any selling shareholders and give the amount of shares s/he will own before and after the Offering                                                          | `selling_shareholders_info`         | -                                                                                                                                                           | **RegA+**               |
| Is the company offering Perks to investors? If yes describe what the perks are and tiers if any:                                                                     | `offering_perks_radio`              | Options: `Yes` or `No`                                                                                                                                      | **RegA+**               |
| Tiers cards _(variable used "locally", not necessary in the request)_                                                                                                | `tiers_list_arr`                    | If `offering_perks_radio` is true, internal variable for Pinia control                                                                                      | **RegA+**               |
| How long do you intend to keep the offer open?                                                                                                                       | `offer_open_duration`               | -                                                                                                                                                           | **RegA+** and **RegCF** |
| Has your board of directors and shareholders authorized the current offering?                                                                                        | `authorized_current_offering_radio` | Options: `Yes` or `No`                                                                                                                                      | **RegA+**               |
| What type of securities are you offering?                                                                                                                            | `securities_offering_type`          | Checkbox options: `Common`, `Preferred`, `Franctional`, `Security Token`, `Digital Securities`, `NFT`, `Stable Coin`,`Straight Debt` or `Convertible Debt ` | **RegA+** and **RegCF** |
| As you are offering convertible debt, what are the terms of the conversion to equity or ownership status?                                                            | `equity_terms_conversion`           | If `securities_offering_type`is`Convertible Debt`                                                                                                           | **RegA+** and **RegCF** |
| Will this offering be done concurrently with any other capital raising (such as an offering to accredited investors)?                                                | `concurrent_raising`                | Options: `Yes` or `No`                                                                                                                                      | **RegCF**               |
| Does the concurrent capital raising include terms or pricing that differs from the current offering?                                                                 | `concurrent_raising_terms`          | Options: `Yes` or `No`                                                                                                                                      | **RegCF**               |
| What are the terms of the conversion to equity or ownership status?                                                                                                  | `conversion_terms`                  | -                                                                                                                                                           | **RegCF**               |
| Will you accept oversubscriptions?                                                                                                                                   | `accept_oversubscriptions`          | Options: `Yes` or `No`                                                                                                                                      | **RegCF**               |
| Up to what amount?                                                                                                                                                   | `oversubscription_limit`            | -                                                                                                                                                           | **RegCF**               |
| How much will you pay the broker or funding portal (i.e., the commission or fixed fee)?                                                                              | `broker_portal_payment`             | Options: `commission` (Commission (4%)) or `fixed_fee` (Fixed Fee ($15,000 USD))                                                                            | **RegCF**               |
| Will the broker or funding portal be receiving shares as well?                                                                                                       | `broker_portal_shares`              | Options: `Yes` or `No`                                                                                                                                      | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                   | **Upload String**                | **Observations**                               | **Regulation** |
| ----------------------------------------------------------------------------------------------------------- | -------------------------------- | ---------------------------------------------- | -------------- |
| Please provide the minutes from the board meeting(s) and shareholder consent (if required). Upload feature: | `co.authorized_current_offering` | If `authorized_current_offering_radio` is true | **RegA+**      |
| If you have a listing or placement agreement with such person(s), please provide it.                        | `co.listing_placement_agreement` | If `engaging_broker_dealer` is true            | **RegCF**      |

</details>

### Proceeds (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Current Offering > Proceeds**
![legal-section--current-offering--proceeds--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/42e4190a-2215-4567-a298-fe5b14f25fd3)

| **Label**                                                                                                                                                                                                                                 | **Variable**                                    | **Observations**                                                                  | **Regulation**          |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------- |
| How will your securities be priced, or what interest rate will the securities bear?                                                                                                                                                       | `securities_pricing_or_interest_rate`           |                                                                                   | **RegA+** and **RegCF** |
| Did you decide the price or interest rate internally, or did you use a valuation service?                                                                                                                                                 | `pricing_decision_source`                       | Options: `internally`(Internally) or `valuation_service` (Valuation Service)      | **RegA+** and **RegCF** |
| Please explain how the valuation was reached. Did it depend on internal projections of cashflow, analysis of comparable companies, or some other method? Share the method you used and the calculations you made to reach this valuation. | `pricing_decision_source_description`           | If `pricing_decision_source` is`internally`                                       | **RegA+** and **RegCF** |
| Please provide their report or a link to their report.                                                                                                                                                                                    | `provide_report_or_link_to_report`              | If `pricing_decision_source` is`valuation_service`                                | **RegA+** and **RegCF** |
| Please detail your use of proceeds (starting with the amount company will receive after paying commission and the costs of the offering). Be specific.                                                                                    | `detailed_use_of_proceeds`                      | -                                                                                 | **RegA+** and **RegCF** |
| Will any of the proceeds be used to make payments (including salary) to officers or directors, or to acquire securities previously issued to affiliates of the company?                                                                   | `proceeds_for_officers_or_affiliate_securities` | Options: `Yes` or `No`                                                            | **RegA+** and **RegCF** |
| Any portion of the proceeds will be used to pay off debt, please give details of the debt (amount, interest rate, date incurred, what debt was used for).                                                                                 | `debt_payment_details`                          | If `proceeds_for_officers_or_affiliate_securities`is true                         | **RegA+** and **RegCF** |
| Are any of the creditors affiliates of the company?                                                                                                                                                                                       | `creditors_as_company_affiliates`               | Options: `Yes` or `No`, if `proceeds_for_officers_or_affiliate_securities`is true | **RegA+** and **RegCF** |
| Describe any assets (e.g., real estate, plant) to be acquired with proceeds, and say who the asset is to be acquired from and at what price. If the proceeds are not enough to acquire the asset, where will the rest come from?          | `asset_acquisition_details`                     | -                                                                                 | **RegA+** and **RegCF** |
| If the total amount of the Offering is not achieved, how will you use the proceeds? What is your fallback plan for other funds you might need?                                                                                            | `use_of_proceeds_and_fallback_plan`             | -                                                                                 | **RegA+**               |
| Has your board of directors and shareholders authorized the current offering?                                                                                                                                                             | `current_offering_authorized`                   | Options: `Yes` or `No`                                                            | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                   | **Upload String**             | **Observations**                                    | **Regulation** |
| ------------------------------------------------------------------------------------------- | ----------------------------- | --------------------------------------------------- | -------------- |
| Please provide their report or a link to their report.                                      | `co.valuation_service_report` | If `pricing_decision_source` is `valuation_service` | **RegA+**      |
| Please provide the minutes from the board meeting(s) and shareholder consent (if required). | `co.minutes_board_meeting`    | If `current_offering_authorized` is true            | **RegCF**      |

</details>

### Costs (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Current Offering > Costs**
![legal-section--current-offering--costs--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/77a19e3f-4178-468f-a39b-636ad27bba65)

| **Label**                                                                                                                                                                                              | **Variable**                         | **Observations**                           | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------ | ------------------------------------------ | -------------- |
| How much will go towards the cost of the offering itself (accountants, lawyers (other than Law Firm and Law Firm Law), other services)? Please itemize each service.                                   | `services`                           | -                                          | **RegA+**      |
| How much will you pay the Broker-Dealer or funding portal (i.e., the commission or fixed fee)?                                                                                                         | `bd_fee_amount`                      | -                                          | **RegA+**      |
| How long do you think the funds you are seeking in this offering will last for? (i.e., your monthly burn rate)                                                                                         | `funds_duration`                     | -                                          | **RegA+**      |
| Have you thought about what your next step will be if you need more money in the future?                                                                                                               | `has_plans_about_future_worths`      | Options: `Yes` or `No`                     | **RegA+**      |
| What might those steps be?                                                                                                                                                                             | `future_worth_steps`                 | If `has_plans_about_future_worths` is true | **RegA+**      |
| What will you do if you can’t raise as much money as you need?                                                                                                                                         | `second_plans_if_worths_inadequate`  | If `has_plans_about_future_worths` is true | **RegA+**      |
| Do you have any other class of securities outstanding, such as preferred stock?                                                                                                                        | `other_securities_outstanding`       | Options: `Yes` or `No`                     | **RegA+**      |
| Has the company sold securities to officers, directors, promoters or other affiliates?                                                                                                                 | `company_sold_securities_affiliates` | Options: `Yes` or `No`                     | **RegA+**      |
| Does your state of incorporation provide preemptive rights for current shareholders or have previous investors been granted preemptive rights (that is, the right to maintain proportional ownership)? | `preemptive_rights_present`          | Options: `Yes` or `No`                     | **RegA+**      |
| Have those preemptive rights for current shareholders been properly waived, both for the anticipated offering, and for any previous capital-raising?                                                   | `preemptive_rights_details`          | If `preemptive_rights_present` is true     | **RegA+**      |
| Will a SEC Transfer Agent keep the books that record who holds your securities?                                                                                                                        | `sec_transfer_agent_records`         | Options: `Yes` or `No`                     | **RegA+**      |
| Name of SEC Transfer Agent                                                                                                                                                                             | `sec_transfer_agent.name`            | If `sec_transfer_agent_records` is true    | **RegA+**      |
| First Name                                                                                                                                                                                             | `sec_transfer_agent.first_name`      | If `sec_transfer_agent_records` is true    | **RegA+**      |
| Last Name                                                                                                                                                                                              | `sec_transfer_agent.last_name`       | If `sec_transfer_agent_records` is true    | **RegA+**      |
| Email Address                                                                                                                                                                                          | `sec_transfer_agent.email`           | If `sec_transfer_agent_records` is true    | **RegA+**      |
| Phone Number                                                                                                                                                                                           | `sec_transfer_agent.phone_number`    | If `sec_transfer_agent_records` is true    | **RegA+**      |
| What is your current and anticipated monthly burn rate?                                                                                                                                                | `current_and_future_burn_rate`       | ?                                          | **RegCF**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                  | **Upload String**               | **Observations**                                | **Regulation** |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------- | ----------------------------------------------- | -------------- |
| Please send us the document that describes the terms of each class of securities (for preferred stock this might be called a Certificate of Designations). | `co.terms_class_securities`     | If `other_securities_outstanding` is true       | **RegA+**      |
| Please have your accountants provide a “dilution table” comparing effective cash contribution of such persons to price of securities to the public.        | `co.sold_securities_affiliates` | If `company_sold_securities_affiliates` is true | **RegA+**      |

</details>

### Details (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Current Offering > Details**
![legal-section--current-offering--details--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/fcf57a8f-ac98-4933-885f-24f35801b965)

| **Label**                                                                                                                                                                                      | **Variable**                              | **Observations**                                     | **Regulation** |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------------------------- | -------------- |
| How will you keep investors informed about the status of the company, and for LLCs, their individual tax liabilities?                                                                          | `investor_status_and_llc_tax_info`        | -                                                    | **RegA+**      |
| Is this acceptable under state law?                                                                                                                                                            | `state_law_acceptability`                 | Options: `Yes` or `No`                               | **RegA+**      |
| Will some investors have more information rights than others?                                                                                                                                  | `information_rights_disparity`            | Options: `Yes` or `No`                               | **RegA+**      |
| Do you want the investment agreement to require investors to waive their right to a jury trial? Be aware, the SEC may raise questions about this provision.                                    | `jury_trial_waiver_provision`             | Options: `Yes` or `No`                               | **RegA+**      |
| Does this IDR relates to an offering under Tier 2 of Regulation A that has already been filed with the SEC?                                                                                    | `idr_regulation_a_tier2_sec_filing`       | Options: `Yes` or `No`                               | **RegA+**      |
| Please provide copies of (or links to) all notice filings made to state regulatory authorities with respect to this offering                                                                   | `state_regulatory_notice_links`           | If `idr_regulation_a_tier2_sec_filing` is true       | **RegA+**      |
| Have you closed on any prior offering of securities, including a completing or closing on any sales in the current offering?                                                                   | `prior_securities_offerings_closure`      | Options: `Yes` or `No`                               | **RegA+**      |
| Please give details of such offering(s), specifying the type of securities offered                                                                                                             | `prior_securities_offering_details`       | If `prior_securities_offerings_closure` is true      | **RegA+**      |
| Please give details specifying the amount of securities offered                                                                                                                                | `prior_securities_offering_amount`        | If `prior_securities_offerings_closure` is true      | **RegA+**      |
| Please give details specifying the dates of such offering                                                                                                                                      | `prior_securities_offering_dates`         | If `prior_securities_offerings_closure` is true      | **RegA+**      |
| Please give details specifying the exemption from SEC registration that was relied on                                                                                                          | `prior_securities_exemption_details`      | If `prior_securities_offerings_closure` is true      | **RegA+**      |
| With respect to Regulation D offerings, did you file a Form D with the SEC and notice filings with the appropriate state(s)?                                                                   | `reg_d_sec_state_filings`                 | Options: `Yes` or `No`                               | **RegA+**      |
| If yes, please provide more details about the type of securities offered:                                                                                                                      | `securities_offered_details`              | If `reg_d_sec_state_filings` is true                 | **RegA+**      |
| Please list the Company’s previous capital-raising efforts, whether successful or not. What securities were offered, in what amounts and what exemptions from SEC registration were relied on? | `prior_capital_raising_details`           | -                                                    | **RegA+**      |
| Have you ever raised capital online on a platform that is NOT a Broker-Dealer?                                                                                                                 | `online_capital_raise_no_broker_platform` | Options: `Yes` or `No`                               | **RegA+**      |
| Please provide details of that offering and that platform                                                                                                                                      | `offering_platform_details`               | If `online_capital_raise_no_broker_platform` is true | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                    | **Upload String**   | **Observations**                               | **Regulation** |
| ---------------------------------------------------------------------------------------------------------------------------- | ------------------- | ---------------------------------------------- | -------------- |
| Please provide copies of (or links to) all notice filings made to state regulatory authorities with respect to this offering | `co.notice_filings` | If `idr_regulation_a_tier2_sec_filing` is true | **RegA+**      |

</details>

### Documents 1 (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Current Offering > Documents 1**
![legal-section--current-offering--documents-1--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/f3efbb6f-484b-4819-a292-33a84d6263da)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                                                                                | **Upload String**                | **Observations**                | **Regulation**          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------- | ------------------------------- | ----------------------- |
| If you have a listing or placement agreement with Broker-Dealer, placement agent or funding platform, please provide it.                                                                                                 | `co.listing_placement_agreement` | Same upload as the "Shares" tab | **RegA+** and **RegCF** |
| What are the terms of the conversion to equity or ownership status?                                                                                                                                                      | `co.terms_conversion`            | -                               | **RegA+** and **RegCF** |
| Please provide the minutes from the board meeting(s) and shareholder consent (if required)                                                                                                                               | `co.minutes_board_meeting`       | -                               | **RegA+** and **RegCF** |
| If this IDR relates to an offering under Tier 2 of Regulation A that has already been filed with the SEC, please provide copies of all notice filings made to state regulatory authorities with respect to this offering | `co.copies_notice_fillings`      | -                               | **RegA+**               |
| If you have, please provide the documents that describes the terms of each class of securities outstanding. For preferred stock this might be called a Certificate of Designations                                       | `co.certificate_designations`    | -                               | **RegA+**               |
| If so, please send us the document that describes the terms of each class of securities. (For preferred stock this might be called a Certificate of Designations).                                                       | `co.terms_class_securities`      | Same upload as the "Costs" tab  | **RegCF**               |

</details>

### Documents 2 (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Current Offering > Documents 2**
![legal-section--current-offering--documents-2--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/5c820abb-d46c-4be2-91e1-cc17801cdcb7)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                                                                                                    | **Upload String**           | **Observations** | **Regulation**          |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- | ---------------- | ----------------------- |
| If the company has sold securities to officers, directors, promoters or other affiliates, please have your accountants provide a “dilution table” comparing effective cash contribution of such persons to price of securities to the public | `co.dilution_table`         | -                | **RegA+**               |
| Report from securities valuation service                                                                                                                                                                                                     | `co.securities_valuation`   | -                | **RegA+** and **RegCF** |
| Any Private Placement Memorandum or equivalent document used in previous offerings (if more than one, provide only those used within last 12 months)                                                                                         | `co.private_placement`      | -                | **RegA+** and **RegCF** |
| Any promotional materials (slide decks, videos, etc.) to be used in this Offering or used as “testing the waters” materials                                                                                                                  | `co.promotional_material`   | -                | **RegA+** and **RegCF** |
| Subscription agreement (if you have one that you prefer to use; otherwise Law Firm will provide this)                                                                                                                                        | `co.subscription_agreement` | -                | **RegA+** and **RegCF** |
| Description of the terms of the securities to be offered                                                                                                                                                                                     | `co.securities_terms`       | -                | **RegCF**               |

</details>

---

## Financial Information (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/financial-information/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "cpa": {
      "cpa_company_name": "string",
      "country": "string",
      "state": "string",
      "city": "string",
      "zip_code": "string",
      "address_1": "string",
      "address_2": "string",
      "first_name": "string",
      "last_name": "string",
      "email_address": "string",
      "mobile_number": "string",
      "details": {
        "accounting_standards_delay_election": "boolean",
        "delay_adoption_of_certain_accounting_standards": "boolean"
      },
      "financial_statements": {
        "financial_statements_end_date": "string",
        "financial_condition_changes": "boolean",
        "company_is_a_startup": "boolean",
        "amount_of_cash_on_hand_and_current_burn_rate": "string",
        "burn_rate_after_offering": "string",
        "company_have_revenues": "boolean",
        "when_do_you_anticipate_first_revenues": "string",
        "things_that_may_affect_when_this_event_occurs": "string"
      },

      // RegCF
      "financial_statements_basis": "string",
      "plans_to_change_to_accrual": "string | null"
    },
    "profits": {
      "has_profits": "boolean",
      "company_cash_burn_rate": "string | null",
      "anticipate_profits_time": "string | null",
      "factors_affect_event_time": "string | null",
      "burn_rate_change": "boolean",
      "anticipate_gross_margins_change": "string",
      "overheads_hq_costs_change": "string",
      "factors_change_cash_burn_rate": "string | null",
      "financial_resources": "string",

      // RegA+
      "commitments_capital_expenditures_year": "string",
      "commitments_capital_expenditures_three_years": "string",
      "filed_taxes": "boolean",
      "explain_taxes_filing": "string | null",

      // RegCF
      "material_changes": "boolean",
      "continuation_current_trends": "boolean",
      "future_financing": "string",
      "concurrent_reg_d": "boolean",
      "separate_reg_cf_reg_d": "string | null"
    },
    "bank_lender": {
      "separate_bank_account": "boolean",
      "bank_officer_contact_info": {
        "bank": "string",
        "first_name": "string",
        "last_name": "string",
        "email_address": "string",
        "mobile_number": "string"
      },
      "outstanding_loans": "boolean",
      "lender_contact_info": {
        "lender_office": "string",
        "first_name": "string",
        "last_name": "string",
        "email_address": "string",
        "mobile_number": "string"
      },

      // RegA
      "liens_on_property": "boolean",
      "internal_controls": "boolean",

      // RegCF
      "tax_filing_years": "string",
      "tax_filing_current": "boolean",
      "bank_accounts_location": "string",
      "property_collateral_liens": "boolean"
    },
    "documents": {
      "???": "???"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/financial-information
```

#### **Payload**:

```json
{
  "tbllisting_id": "string",
  "cpa": {
    "cpa_company_name": "string",
    "country": "string",
    "state": "string",
    "city": "string",
    "zip_code": "string",
    "address_1": "string",
    "address_2": "string",
    "first_name": "string",
    "last_name": "string",
    "email_address": "string",
    "mobile_number": "string",
    "details": {
      "accounting_standards_delay_election": "boolean",
      "delay_adoption_of_certain_accounting_standards": "boolean"
    },
    "financial_statements": {
      "financial_statements_end_date": "string",
      "financial_condition_changes": "boolean",
      "company_is_a_startup": "boolean",
      "amount_of_cash_on_hand_and_current_burn_rate": "string",
      "burn_rate_after_offering": "string",
      "company_have_revenues": "boolean",
      "when_do_you_anticipate_first_revenues": "string",
      "things_that_may_affect_when_this_event_occurs": "string"
    },

    // RegCF
    "financial_statements_basis": "string",
    "plans_to_change_to_accrual": "string | null"
  },
  "profits": {
    "has_profits": "boolean",
    "company_cash_burn_rate": "string | null",
    "anticipate_profits_time": "string | null",
    "factors_affect_event_time": "string | null",
    "burn_rate_change": "boolean",
    "anticipate_gross_margins_change": "string",
    "overheads_hq_costs_change": "string",
    "factors_change_cash_burn_rate": "string | null",
    "financial_resources": "string",

    // RegA+
    "commitments_capital_expenditures_year": "string",
    "commitments_capital_expenditures_three_years": "string",
    "filed_taxes": "boolean",
    "explain_taxes_filing": "string | null",

    // RegCF
    "material_changes": "boolean",
    "continuation_current_trends": "boolean",
    "future_financing": "string",
    "concurrent_reg_d": "boolean",
    "separate_reg_cf_reg_d": "string | null"
  },
  "bank_lender": {
    "separate_bank_account": "boolean",
    "bank_officer_contact_info": {
      "bank": "string",
      "first_name": "string",
      "last_name": "string",
      "email_address": "string",
      "mobile_number": "string"
    },
    "outstanding_loans": "boolean",
    "lender_contact_info": {
      "lender_office": "string",
      "first_name": "string",
      "last_name": "string",
      "email_address": "string",
      "mobile_number": "string"
    },

    // RegA
    "liens_on_property": "boolean",
    "internal_controls": "boolean",

    // RegCF
    "tax_filing_years": "string",
    "tax_filing_current": "boolean",
    "bank_accounts_location": "string",
    "property_collateral_liens": "boolean"
  },
  "documents": {
    "???": "???"
  }
}
```

</details>

### CPA (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Financial Information > CPA**
![legal-section--financial-information--cpa--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/dd321b5b-1fce-4463-8f20-587dd1c4ddbb)

| **Label**                                                                                                                                                     | **Variable**                                                         | **Observations**                                          | **Regulation**          |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------- | ----------------------- |
| CPA Company Name                                                                                                                                              | `cpa_company_name`                                                   | -                                                         | **RegA+** and **RegCF** |
| Country                                                                                                                                                       | `country`                                                            | -                                                         | **RegA+** and **RegCF** |
| State/Province                                                                                                                                                | `state`                                                              | -                                                         | **RegA+** and **RegCF** |
| City                                                                                                                                                          | `city`                                                               | -                                                         | **RegA+** and **RegCF** |
| Zip/Postal Code                                                                                                                                               | `zip_code`                                                           | -                                                         | **RegA+** and **RegCF** |
| Address                                                                                                                                                       | `address_1`                                                          | -                                                         | **RegA+** and **RegCF** |
| Apartment / Suite / Unit Number                                                                                                                               | `address_2`                                                          | -                                                         | **RegA+** and **RegCF** |
| First Name                                                                                                                                                    | `first_name`                                                         | -                                                         | **RegA+** and **RegCF** |
| Last Name                                                                                                                                                     | `last_name`                                                          | -                                                         | **RegA+** and **RegCF** |
| Email Address                                                                                                                                                 | `email_address`                                                      | -                                                         | **RegA+** and **RegCF** |
| Mobile Number                                                                                                                                                 | `mobile_number`                                                      | -                                                         | **RegA+** and **RegCF** |
| Do you want to make your one-time election to delay adoption of certain accounting standards as directed by Section 404(b) of the Sarbanes Oxley Act of 2002? | `details.accounting_standards_delay_election`                        | Options: `Yes` or `No`                                    | **RegA+**               |
| If you are planning to list on a national securities exchange following the offering, have you confirmed the accountant is registered with the PCAOB?         | `details.delay_adoption_of_certain_accounting_standards`             | Options: `Yes` or `No`                                    | **RegA+**               |
| What is the end date of the period covered by the financial statements you will be providing to investors?                                                    | `financial_statements.financial_statements_end_date`                 | -                                                         | **RegA+** and **RegCF** |
| Have any material changes to the financial condition of the company occurred since the end dates of the financial statements?                                 | `financial_statements.financial_condition_changes`                   | Options: `Yes` or `No`                                    | **RegA+**               |
| Is your company a startup?                                                                                                                                    | `financial_statements.company_is_a_startup`                          | Options: `Yes` or `No`                                    | **RegA+**               |
| How much cash on hand do you have and what is your current burn rate?                                                                                         | `financial_statements.amount_of_cash_on_hand_and_current_burn_rate`  | If `financial_statements.company_is_a_startup` is true    | **RegA+**               |
| What will your burn rate be after the Offering?                                                                                                               | `financial_statements.burn_rate_after_offering`                      | If `financial_statements.company_is_a_startup` is true    | **RegA+**               |
| Does the company have revenues?                                                                                                                               | `financial_statements.company_have_revenues`                         | Options: `Yes` or `No`                                    | **RegA+**               |
| When do you anticipate first revenues?                                                                                                                        | `financial_statements.when_do_you_anticipate_first_revenues`         | If `financial_statements.company_have_revenues` is true   | **RegA+**               |
| What things may affect when that event occurs?                                                                                                                | `financial_statements.things_that_may_affect_when_this_event_occurs` | If `financial_statements.company_have_revenues` is true   | **RegA+**               |
| Are your financial statements prepared on a cash or accrual basis?                                                                                            | `financial_statements_basis`                                         | Options: `cash` (Cash) or `accrual_basis` (Accrual basis) | **RegCF**               |
| Are there any plans to change to accrual?                                                                                                                     | `plans_to_change_to_accrual`                                         | -                                                         | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Profits (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Financial Information > Profits**
![legal-section--financial-information--profits--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/9924a597-b42f-47b7-9829-9a00463df27b)

| **Label**                                                                                                                     | **Variable**                                   | **Observations**                                  | **Regulation**          |
| ----------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- | ------------------------------------------------- | ----------------------- |
| Does the company have profits?                                                                                                | `has_profits`                                  | Options: `Yes` or `No`                            | **RegA+** and **RegCF** |
| How much cash does the company currently have on hand, and what is its burn rate?                                             | `company_cash_burn_rate`                       |                                                   | **RegA+** and **RegCF** |
| When do you anticipate profits?                                                                                               | `anticipate_profits_time`                      | If `has_profits` is false                         | **RegA+** and **RegCF** |
| What things may affect when that event occurs?                                                                                | `factors_affect_event_time`                    | If `has_profits` is false                         | **RegA+** and **RegCF** |
| Will that burn rate change after the offering?                                                                                | `burn_rate_change`                             | Options: `Yes` or `No`, If `has_profits` is false | **RegA+** and **RegCF** |
| How do you anticipate gross margins changing over the coming year and what events could affect them?                          | `anticipate_gross_margins_change`              |                                                   | **RegA+** and **RegCF** |
| How will overheads or HQ costs change over the coming year?                                                                   | `overheads_hq_costs_change`                    |                                                   | **RegA+** and **RegCF** |
| What would change that?                                                                                                       | `factors_change_cash_burn_rate`                |                                                   | **RegA+** and **RegCF** |
| What commitments do you have to make capital expenditures or repay debt over the coming year?                                 | `commitments_capital_expenditures_year`        |                                                   | **RegA+**               |
| What commitments do you have to make capital expenditures or repay debt over the next three years?                            | `commitments_capital_expenditures_three_years` |                                                   | **RegA+**               |
| What other financial resources do you have (for example, bank lines of credit, cash)?                                         | `financial_resources`                          |                                                   | **RegA+** and **RegCF** |
| Has the company filed federal and state taxes?                                                                                | `filed_taxes`                                  | Options: `Yes` or `No`                            | **RegA+**               |
| Please explain why                                                                                                            | `explain_taxes_filing`                         | If `filed_taxes` is false                         | **RegA+**               |
| Have any material changes to the financial condition of the company occurred since the end dates of the financial statements? | `material_changes`                             | Options: `Yes` or `No`                            | **RegCF**               |
| Are current trends in the financial statements likely to continue?                                                            | `continuation_current_trends`                  | Options: `Yes` or `No`                            | **RegCF**               |
| After this offering, what are the future financing needs of the company?                                                      | `future_financing`                             |                                                   | **RegCF**               |
| Do you have a concurrent Reg D offering?                                                                                      | `concurrent_reg_d`                             | Options: `Yes` or `No`                            | **RegCF**               |
| Please specify the needs after your Reg CF separately from your Reg D offering.                                               | `separate_reg_cf_reg_d`                        |                                                   | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                              | **Upload String**   | **Observations**         | **Regulation** |
| -------------------------------------- | ------------------- | ------------------------ | -------------- |
| Please provide a tax return transcript | `fi.tax_transcript` | If `filed_taxes` is true | **RegA+**      |

</details>

### Bank / Lender (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Financial Information > Bank / Lender**
![legal-section--financial-information--bank-lender--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/0d16f531-8100-4f91-92db-cce5db101188)

| **Label**                                                                                                                          | **Variable**                              | **Observations**                   | **Regulation**          |
| ---------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------- | ---------------------------------- | ----------------------- |
| Do you have a separate bank account for the Company?                                                                               | `separate_bank_account`                   | Options: `Yes` or `No`             | **RegA+** and **RegCF** |
| Bank                                                                                                                               | `bank_officer_contact_info.bank`          | If `separate_bank_account` is true | **RegA+** and **RegCF** |
| First Name                                                                                                                         | `bank_officer_contact_info.first_name`    | If `separate_bank_account` is true | **RegA+** and **RegCF** |
| Last Name                                                                                                                          | `bank_officer_contact_info.last_name`     | If `separate_bank_account` is true | **RegA+** and **RegCF** |
| Email Address                                                                                                                      | `bank_officer_contact_info.email_address` | If `separate_bank_account` is true | **RegA+** and **RegCF** |
| Mobile Number                                                                                                                      | `bank_officer_contact_info.mobile_number` | If `separate_bank_account` is true | **RegA+** and **RegCF** |
| Does the company have any outstanding loans from a lender?                                                                         | `outstanding_loans`                       | Options: `Yes` or `No`             | **RegA+** and **RegCF** |
| Lender Office                                                                                                                      | `lender_contact_info.lender_office`       | If `outstanding_loans` is true     | **RegA+** and **RegCF** |
| First Name                                                                                                                         | `lender_contact_info.first_name`          | If `outstanding_loans` is true     | **RegA+** and **RegCF** |
| Last Name                                                                                                                          | `lender_contact_info.last_name`           | If `outstanding_loans` is true     | **RegA+** and **RegCF** |
| Email Address                                                                                                                      | `lender_contact_info.email_address`       | If `outstanding_loans` is true     | **RegA+** and **RegCF** |
| Mobile Number                                                                                                                      | `lender_contact_info.mobile_number`       | If `outstanding_loans` is true     | **RegA+** and **RegCF** |
| Are there any liens on any of the Company’s property?                                                                              | `liens_on_property`                       | Options: `Yes` or `No`             | **RegA+**               |
| Does the company have internal controls in place for accounting, or any other regulatory compliance obligations?                   | `internal_controls`                       | Options: `Yes` or `No`             | **RegA+**               |
| For what years has the company filed federal and state taxes?                                                                      | `tax_filing_years`                        | -                                  | **RegCF**               |
| Is the company current on its tax filings?                                                                                         | `tax_filing_current`                      | Options: `Yes` or `No`             | **RegCF**               |
| Where does the company maintain bank accounts?                                                                                     | `bank_accounts_location`                  | -                                  | **RegCF**               |
| Has the company pledged any property or assets as collateral or had any liens filed against the property or assets of the company? | `property_collateral_liens`               | Options: `Yes` or `No`             | **--**RegCF\*\*         |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                      | **Upload String**        | **Observations**                   | **Regulation** |
| ------------------------------------------------------------------------------ | ------------------------ | ---------------------------------- | -------------- |
| Please complete the Appendix C (download here), then attach in the field below | `fi.appendix_c`          | If `separate_bank_account` is true | **RegA+**      |
| Please provide a copy of the loan agreement                                    | `fi.copy_loan_agreement` | If `outstanding_loans` is true     | **RegA+**      |

</details>

### Documents 1 (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Financial Information > Documents 1**
![legal-section--financial-information--documents-1--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/1fef6f1c-bd70-4c00-bae6-f710bb1868bf)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                                                                | **Upload String**                          | **Observations** | **Regulation** |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------ | ---------------- | -------------- |
| Financial statements covering the prior two fiscal years of operations (if applicable)                                                                                   | `fi.statements_two_fiscal_years`           | -                | **RegA+**      |
| Any interim financial statements (monthly or quarterly)                                                                                                                  | `fi.statement_interim_financial`           | -                | **RegA+**      |
| Any letters received from accountants or previous accountants relating to financial statements or their work on the financial statements (e.g., not relating to billing) | `fi.letters_accountants`                   | -                | **RegA+**      |
| (If you intend to use forward-looking information in the OC): financial projections covering the next 12 months                                                          | `fi.projections`                           | -                | **RegA+**      |
| “Dilution table” from your accountants, if company has sold any securities to insiders in the last 12 months                                                             | `fi.dilution_table`                        | -                | **RegA+**      |
| If the company has any outstanding loans from a lender, please provide a copy of the loan agreement                                                                      | `fi.outstanding_loan_agreement`            | -                | **RegCF**      |
| Accountant reviewed or audited financial statements and report                                                                                                           | `fi.reviewed_financial_statements`         | -                | **RegCF**      |
| Bank statements for the prior two months                                                                                                                                 | `fi.prior_two_months_statements`           | -                | **RegCF**      |
| Completed Financial Institution Verification Release form                                                                                                                | `fi.institution_verification_release_form` | -                | **RegCF**      |
| Federal and state tax returns from the prior tax year                                                                                                                    | `fi.prior_tax_year_returns`                | -                | **RegCF**      |

</details>

### Documents 2 (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Financial Information > Documents 2**
![legal-section--financial-information--documents-2--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/a26dd158-9910-4019-9dd4-ab6326781adc)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                | **Upload String**           | **Observations** | **Regulation** |
| -------------------------------------------------------------------------------------------------------- | --------------------------- | ---------------- | -------------- |
| Current federal and state tax return transcripts                                                         | `fi.current_federal`        | -                | **RegA+**      |
| Valuation report, if any was produced                                                                    | `fi.valuation_report`       | -                | **RegA+**      |
| Any loan agreements the company is party to                                                              | `fi.loan_agreements`        | -                | **RegA+**      |
| Any loan applications relating to loans the company has taken or applied for                             | `fi.loan_applications`      | -                | **RegA+**      |
| Any document related to liens against the company or held by the company                                 | `fi.docs_liens`             | -                | **RegA+**      |
| Any documentation relating to the company's internal controls                                            | `fi.docs_internal_controls` | -                | **RegA+**      |
| Financial Projections (Excel file; Include growth assumptions & formulas broken out by month or quarter) | `fi.financial_projections`  | -                | **RegCF**      |
| Auditor's “letter to management” following audit of financial statements, if applicable                  | `fi.auditor_letter`         | -                | **RegCF**      |
| Outstanding loan agreements, if any                                                                      | `fi.outstanding_loans`      | -                | **RegCF**      |
| Lien filing against the company or its assets, if any                                                    | `fi.lien_filing`            | -                | **RegCF**      |

</details>

---

## Intellectual Property (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/intellectual-property/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "details": {
      "has_patents_copyrights_trademarks": "boolean",
      "patent_number": "string",
      "applied_patents_copyrights_trademarks": "boolean",
      "have_you_undertaken_any_ip_evaluation_by_third_party": "boolean",

      // RegA+
      "how_do_you_know_intellectual_property": "string",
      "have_they_transferred_it_to_the_company": "string",
      "what_patents_or_other_intellectual_property_company_rely_on": "string",
      "any_threats_to_your_intellectual_property_portfolio": "boolean",

      // RegCF
      "company_reliance_on_intellectual_property": "boolean",
      "explain_intellectual_property_reliance": "string | null"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/intellectual-property
```

#### **Payload**:

```json
{
  "tbllisting_id": "string",
  "details": {
    "has_patents_copyrights_trademarks": "boolean",
    "patent_number": "string",
    "applied_patents_copyrights_trademarks": "boolean",
    "have_you_undertaken_any_ip_evaluation_by_third_party": "boolean",

    // RegA+
    "how_do_you_know_intellectual_property": "string",
    "have_they_transferred_it_to_the_company": "string",
    "what_patents_or_other_intellectual_property_company_rely_on": "string",
    "any_threats_to_your_intellectual_property_portfolio": "boolean",

    // RegCF
    "company_reliance_on_intellectual_property": "boolean",
    "explain_intellectual_property_reliance": "string | null"
  }
}
```

</details>

### Details (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Intellectual Property > Details**
![legal-section--intellectual-property--details--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/a9ad2ad0-2e5c-4b16-a92c-1294e1190a4c)

| **Label**                                                                                                                | **Variable**                                                  | **Observations**                               | **Regulation**          |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- | ---------------------------------------------- | ----------------------- |
| Do you currently own any patents, copyrights, or trademarks?                                                             | `has_patents_copyrights_trademarks`                           | Options: `Yes` or `No`                         | **RegA+** and **RegCF** |
| Please provide the patent number.                                                                                        | `patent_number`                                               | If `has_patents_copyrights_trademarks` is true | **RegA+** and **RegCF** |
| Have you applied for any patents, copyrights, or trademarks?                                                             | `applied_patents_copyrights_trademarks`                       | Options: `Yes` or `No`                         | **RegA+** and **RegCF** |
| How do you know the Company owns and can protect that intellectual property?                                             | `how_do_you_know_intellectual_property`                       | -                                              | **RegA+**               |
| If any employees or officers originally had title to the intellectual property, have they transferred it to the Company? | `have_they_transferred_it_to_the_company`                     | -                                              | **RegA+**               |
| What patents or other intellectual property does the Company rely on?                                                    | `what_patents_or_other_intellectual_property_company_rely_on` | -                                              | **RegA+**               |
| Are there any threats to your intellectual property portfolio?                                                           | `any_threats_to_your_intellectual_property_portfolio`         | Options: `Yes` or `No`                         | **RegA+**               |
| Have you undertaken any IP audit, IP evaluation, or patent evaluation by a third party?                                  | `have_you_undertaken_any_ip_evaluation_by_third_party`        | Options: `Yes` or `No`                         | **RegA+** and **RegCF** |
| Does the company rely on any intellectual property?                                                                      | `company_reliance_on_intellectual_property`                   | Options: `Yes` or `No`                         | **RegCF**               |
| Explain                                                                                                                  | `explain_intellectual_property_reliance`                      | -                                              | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                | **Upload String**             | **Observations**                                   | **Regulation** |
| -------------------------------------------------------- | ----------------------------- | -------------------------------------------------- | -------------- |
| Please provide a cover page for the IP protection filing | `ip.cover_page_ip_protection` | If `applied_patents_copyrights_trademarks` is true | **RegA+**      |

</details>

### Documents (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Intellectual Property > Documents**
![legal-section--intellectual-property--documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/66e5db68-5889-4d83-b773-ed6d8b3b4abb)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                               | **Upload String**         | **Observations** | **Regulation** |
| ----------------------------------------------------------------------- | ------------------------- | ---------------- | -------------- |
| Cover page for any patent, copyright, or trademark application          | `ip.cover_page_patent`    | -                | **RegA+**      |
| Agreements assigning any patent, copyright, or trademark to the Company | `ip.agreements_patent`    | -                | **RegA+**      |
| Any third-party IP audit or evaluation                                  | `ip.third_party_ip_audit` | -                | **RegCF**      |

</details>

---

## Business Risks (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/business-risks/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "market": {
      "principal_risks_faced_by_company": "string",
      "anticipated_legal_regulatory_changes": "string",
      "important_potential_regulatory_changes": "string",
      "competitors_with_more_resources": "boolean",
      "competitor_pricing_ability": "boolean",
      "competitor_pricing_details": "string | null",
      "market_trends": "string",
      "grasp_of_market_size": "boolean",
      "new_market": "boolean",
      "potential_changes_in_market_size": "string",
      "sources_for_market_size_estimation": "string",

      // RegCF
      "market_size": "string"
    },
    "company": {
      "reliance_on_unique_providers": "string",
      "contingency_plan_for_unavailable_service": "string",
      "business_changes_without_additional_funding": "string",
      "survival_strategy": "string",
      "employee_recruitment_success": "boolean",
      "obstacles_to_recruiting": "string",
      "key_employees_critical_to_operations": "string",
      "confidence_in_cyber_security": "string",
      "focus_of_cyber_attack_and_protection_strategy": "string",
      "cyber_attack_insurance": "boolean"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/business-risks
```

#### **Payload**:

```json
{
  "tbllisting_id": "string",
  "market": {
    "principal_risks_faced_by_company": "string",
    "anticipated_legal_regulatory_changes": "string",
    "important_potential_regulatory_changes": "string",
    "competitors_with_more_resources": "boolean",
    "competitor_pricing_ability": "boolean",
    "competitor_pricing_details": "string | null",
    "market_trends": "string",
    "grasp_of_market_size": "boolean",
    "new_market": "boolean",
    "potential_changes_in_market_size": "string",
    "sources_for_market_size_estimation": "string",

    // RegCF
    "market_size": "string"
  },
  "company": {
    "reliance_on_unique_providers": "string",
    "contingency_plan_for_unavailable_service": "string",
    "business_changes_without_additional_funding": "string",
    "survival_strategy": "string",
    "employee_recruitment_success": "boolean",
    "obstacles_to_recruiting": "string",
    "key_employees_critical_to_operations": "string",
    "confidence_in_cyber_security": "string",
    "focus_of_cyber_attack_and_protection_strategy": "string",
    "cyber_attack_insurance": "boolean"
  }
}
```

</details>

### Market (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business Risk > Market**
![legal-section--business-risks--market--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/9998ef60-cedf-4b1c-b2f5-5e63844e6505)

| **Label**                                                                                                                           | **Variable**                             | **Observations**                         | **Regulation**          |
| ----------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- | ---------------------------------------- | ----------------------- |
| What do you see as the principal risks faced by your company?                                                                       | `principal_risks_faced_by_company`       | -                                        | **RegA+** and **RegCF** |
| Please describe any anticipated legal or regulatory changes that will impact the company or its industry.                           | `anticipated_legal_regulatory_changes`   | -                                        | **RegA+** and **RegCF** |
| Are there any regulatory changes that aren’t pending but that would be important if they happened?                                  | `important_potential_regulatory_changes` | -                                        | **RegA+** and **RegCF** |
| Do any of your competitors have more resources than you do?                                                                         | `competitors_with_more_resources`        | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Do any of your competitors have the ability to make pricing changes that you can’t match or that would be painful to have to match? | `competitors_pricing_changes`            | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Please give details                                                                                                                 | `competitor_pricing_details`             | If `competitors_pricing_changes` is true | **RegA+** and **RegCF** |
| Please describe any current or anticipated trends in the market that may impact the company                                         | `market_trends`                          | -                                        | **RegA+** and **RegCF** |
| Do you have a good grasp of the market size for your service or product?                                                            | `grasp_of_market_size`                   | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Is it a new market?                                                                                                                 | `new_market`                             | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| How might it change, and in response to what?                                                                                       | `potential_changes_in_market_size`       | -                                        | **RegA+** and **RegCF** |
| What are the sources you use to estimate the market size?                                                                           | `sources_for_market_size_estimation`     | -                                        | **RegA+** and **RegCF** |
| What is the market size for your service or product?                                                                                | `market_size`                            | -                                        | **RegCF**               |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Company (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business Risk > Company**
![legal-section--business-risks--company--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/4cde5835-4abd-4773-89f8-741b5d764503)

| **Label**                                                                                                                                                                                           | **Variable**                                    | **Observations**       | **Regulation** |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------- | ---------------------- | -------------- |
| Please describe any good or service you rely on that is only provided by one or a few providers (e.g. reliance on one vendor to provide a unique ingredient or maintenance on essential equipment). | `reliance_on_unique_providers`                  | -                      | **RegA+**      |
| What will you do if you can’t access that service or product?                                                                                                                                       | `contingency_plan_for_unavailable_service`      | -                      | **RegA+**      |
| What changes to your business will you make if you can’t raise more money in the future?                                                                                                            | `business_changes_without_additional_funding`   | -                      | **RegA+**      |
| Will you be able to survive, and how?                                                                                                                                                               | `survival_strategy`                             | -                      | **RegA+**      |
| Are you able to get the employees you need with the right qualifications?                                                                                                                           | `employee_recruitment_success`                  | Options: `Yes` or `No` | **RegA+**      |
| What are the obstacles you face to getting the right people on your team?                                                                                                                           | `obstacles_to_recruiting`                       | -                      | **RegA+**      |
| Is there any particular employee or group of employees that are important to the company being able to produce its services or product, or research future services or products?                    | `key_employees_critical_to_operations`          | -                      | **RegA+**      |
| How confident are you that your records, systems and technology cannot be hacked?                                                                                                                   | `confidence_in_cyber_security`                  | -                      | **RegA+**      |
| If bad actors were to try to disrupt your operations which aspect of your technology would they focus on and how would you protect it?                                                              | `focus_of_cyber_attack_and_protection_strategy` | -                      | **RegA+**      |
| Do you have any insurance for cyber-attacks?                                                                                                                                                        | `cyber_attack_insurance`                        | Options: `Yes` or `No` | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Documents (Tab)

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Business Risk > Documents**
![legal-section--business-risks--documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/41e4e22e-22b5-4de3-b901-57000b9e21c1)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                         | **Upload String**  | **Observations** | **Regulation** |
| ------------------------------------------------- | ------------------ | ---------------- | -------------- |
| Any risk analysis performed by or for the company | `br.risk_analysis` | -                | **RegA+**      |

</details>

---

## Marketing / Additional Checks (Modal)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/marketing-additional-checks/${listingId}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "general": {
      "intent_publicized_through_advertising": "boolean",
      "cooperation_in_producing_reports": "boolean",
      "details_of_cooperation_and_provided_information": "string",
      "prepared_additional_materials_for_investors": "boolean",
      "copy_or_link_of_additional_materials": "string",
      "intent_to_provide_incomplete_materials": "boolean",
      "interviews_with_media_about_company_plans": "boolean"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/marketing-additional-checks
```

#### **Payload**:

```json
{
  "tbllisting_id": "string",
  "general": {
    "intent_publicized_through_advertising": "boolean",
    "cooperation_in_producing_reports": "boolean",
    "details_of_cooperation_and_provided_information": "string",
    "prepared_additional_materials_for_investors": "boolean",
    "copy_or_link_of_additional_materials": "string",
    "intent_to_provide_incomplete_materials": "boolean",
    "interviews_with_media_about_company_plans": "boolean"
  }
}
```

</details>

### General (Tab) // modal without tabs

<details open>
<summary>Labels and Variables</summary>

**Legal Section > Marketing / Additional Checks > General**
![legal-section--marketing-and-additional-checks--general--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/4d62e764-6bc5-4bf2-9fed-56d55828b11a)

| **Label**                                                                                                                                                                                                                                       | **Variable**                                      | **Observations**                                         | **Regulation** |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | -------------------------------------------------------- | -------------- |
| Have you publicized your intent to offer securities through advertising or social media?                                                                                                                                                        | `intent_publicized_through_advertising`           | Options: `Yes` or `No`                                   | **RegA+**      |
| Have you agreed with any person to cooperate with them in producing a “research report” or “commercial due diligence report” or any kind of report on the company or the investment opportunity, whether you are required to pay for it or not? | `cooperation_in_producing_reports`                | Options: `Yes` or `No`                                   | **RegA+**      |
| Please give details, and provide us with the same information that you provided the person writing the report                                                                                                                                   | `details_of_cooperation_and_provided_information` | If `cooperation_in_producing_reports` is true            | **RegA+**      |
| Has the Company prepared any additional materials for investors? This includes videos, slide-decks, FAQs, etc.                                                                                                                                  | `prepared_additional_materials_for_investors`     | Options: `Yes` or `No`                                   | **RegA+**      |
| Please provide a copy or link of these materials                                                                                                                                                                                                | `copy_or_link_of_additional_materials`            | If `prepared_additional_materials_for_investors` is true | **RegA+**      |
| Is the Company intending to provide additional materials to investors that are not yet completed?                                                                                                                                               | `intent_to_provide_incomplete_materials`          | Options: `Yes` or `No`                                   | **RegA+**      |
| Has the Company conducted any interviews with media that included discussions of the Company's plans?                                                                                                                                           | `interviews_with_media_about_company_plans`       | Options: `Yes` or `No`                                   | **RegA+**      |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                     | **Upload String**           | **Observations**                                         | **Regulation** |
| ------------------------------------------------------------------------------------------------------------- | --------------------------- | -------------------------------------------------------- | -------------- |
| Please provide copies of that advertising                                                                     | `mac.copies_ad`             | If `intent_publicized_through_advertising` is true       | **RegA+**      |
| Please give details, and provide us with the same information that you provided the person writing the report | `mac.information_report`    | If `cooperation_in_producing_reports` is true            | **RegA+**      |
| Please provide a copy or link of these materials                                                              | `mac.research_report`       | If `prepared_additional_materials_for_investors` is true | **RegA+**      |
| Please provide a copy or transcript of such interviews                                                        | `mac.interviews_transcript` | If `interviews_with_media_about_company_plans` is true   | **RegA+**      |

</details>

---

# Payment Processing Requirements (Section)

> !!NOT INTEGRATED YET!!

![payment-processing-requirements-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/5906042b-3ab2-4faa-8e3f-d3d161da8161)

Same request used in [Upload Files (Endpoint)](#upload-files-endpoint)

<details open>
<summary>Labels and Variables</summary>

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**          | **Upload String**   | **Observations** | **Regulation** |
| ------------------ | ------------------- | ---------------- | -------------- |
| Escrow             | `ppr.escrow`        |                  | **RegA+**      |
| Credit Card        | `ppr.credit_card`   |                  | **RegA+**      |
| ACH, Wire Transfer | `ppr.wire_transfer` |                  | **RegA+**      |
| Crypto             | `ppr.crypto`        |                  | **RegA+**      |

</details>

---

# Transfer Agent Section (Section)

![regulatory-transfer-agent-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/573d30ec-d485-4eee-9dde-177c977ab730)

## Company Information (Modal)

### Details (Tab)

Same request used in [Details](#details-tab) from "Legal Section > Company Information > Details"

### CapTable Overview (Tab)

Same request used in [CapTable Overview](#captable-overview-tab) from "Legal Section > Company Information > CapTable Overview"

---

## Offering Details (Modal)

### Details (Tab)

<details open>
<summary>Request and Response (Integration API)</summary>

> **Important**
>
> _Endpoint:_ > `Transfer Agent Section > Offering Details > Details` and `Transfer Agent Section > Offering Details > Payment Option`

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/offering-details/${listingId}
```

#### **Payload** :

```json
{
  "data": {
    "id": 7,
    "tbllisting_id": "string",
    "details": {
      "private_label_url": "string", // **Important:** data passed by BE, not editable (this data only exists in GET)
      "offering_tier": "string",
      "invest_page_url": "string",
      "has_ssl_certificate": "string",
      "raise_amount": "string",
      "pre_money_valuation": "string",
      "type_of_offering": "string",
      "security_type": "string",
      "type_of_round": "string",
      "recurring_investment": "string",
      "fractionalize": "string",
      "price_per": "string",
      "min_investment": "string",
      "decimal_point_preference": "string",

      "revenue_share": "boolean",
      "revenue_percent": "string | null",
      "revenue_type": "string | null",

      "dividend": "boolean",
      "dividend_percent": "string | null",
      "dividend_type": "string | null",

      "warrants": "boolean",
      "type_of_warrant": "string | null",
      "price_per_warrant": "string | null",
      "term_of_warrants_in_months": "string | null",

      "selling_shareholders": "string",
      "min_amount_raise": "string",
      "min_amount_shares": "string",
      "min_amount_shareholders": "string",

      "has_subscription_agreement": "boolean"
    },
    "payment_option": {
      "payment_credit_card": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_value": "string", // percentage fixed

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_ach": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_type": "string",
        "processor_fee_value": "string",

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_eft": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_type": "string",
        "processor_fee_value": "string",

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_wire_transfer": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_value": "string", // amount fixed

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_crypto": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean"
      },
      "payment_tapgoira": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",
        "investor_fee_value": "string" // amount fixed
      },
      "payment_ira": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean"
      },
      "payment_mail_in_check": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_value": "string", // amount fixed

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string",

        "address_to": "string"
      },
      "charging_a_payment_fee": "boolean",
      "fee_schedule_details": "string"
    }
    // "created_at": "2024-03-20 17:47:15",
    // "updated_at": "2024-03-20 18:25:20",
    // "deleted_at": null
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/offering-details
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "number",
    "details": {
      // "private_label_url": "string", // **Important:** data passed by BE, not editable (this data does not exist in the POST)
      "offering_tier": "string",
      "invest_page_url": "string",
      "has_ssl_certificate": "string",
      "raise_amount": "string",
      "pre_money_valuation": "string",
      "type_of_offering": "string",
      "security_type": "string",
      "type_of_round": "string",
      "recurring_investment": "string",
      "fractionalize": "string",
      "price_per": "string",
      "min_investment": "string",
      "decimal_point_preference": "string",

      "revenue_share": "boolean",
      "revenue_percent": "string | null",
      "revenue_type": "string | null",

      "dividend": "boolean",
      "dividend_percent": "string | null",
      "dividend_type": "string | null",

      "warrants": "boolean",
      "type_of_warrant": "string | null",
      "price_per_warrant": "string | null",
      "term_of_warrants_in_months": "string | null",

      "selling_shareholders": "string",
      "min_amount_raise": "string",
      "min_amount_shares": "string",
      "min_amount_shareholders": "string",

      "has_subscription_agreement": "boolean"
    },
    "payment_option": {
      "payment_credit_card": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_value": "string", // percentage fixed

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_ach": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_type": "string",
        "processor_fee_value": "string",

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_eft": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_type": "string",
        "processor_fee_value": "string",

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_wire_transfer": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_value": "string", // amount fixed

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string"
      },
      "payment_crypto": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean"
      },
      "payment_tapgoira": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",
        "investor_fee_value": "string" // amount fixed
      },
      "payment_ira": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean"
      },
      "payment_mail_in_check": {
        "is_editing": "boolean",
        "accepting_toggle": "boolean",

        "processor_fee_value": "string", // amount fixed

        "investor_fee_toggle": "boolean",
        "investor_fee_type": "string",
        "investor_fee_value": "string",

        "address_to": "string"
      },
      "charging_a_payment_fee": "boolean",
      "fee_schedule_details": "string"
    }
  }
}
```

> **Important**
>
> _Endpoint:_ > `Transfer Agent Section > Offering Details > Bonus and Perks`

#### **GET**:

```plaintext
/api/dealroom/draft-pending/offering-details/tiers/${listingId}
```

#### **Payload** :

```json
{
  "data": [
    {
      "id": "number",
      "tier_number": "string",
      "tier_type": "string",
      "tier_specify": "string | null",
      "tier_value": "string",
      "tier_value_2": "string",
      "tier_custom": "string",
      "bonus_type": "string | null",
      "bonus_value": "string",
      "perks": "string[]"
    }
  ]
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/offering-details/tiers/${listingId}
```

#### **Payload**:

```json
[
  {
    "tier_number": "string",
    "tier_type": "string",
    "tier_specify": "string | null",
    "tier_value": "string",
    "tier_value_2": "string",
    "tier_custom": "string",
    "bonus_type": "string | null",
    "bonus_value": "string",
    "perks": "string[]",

    "enable_bonus_shares": "boolean", // internal variables toggle
    "enable_perks": "boolean" // internal variables toggle
  }
]
```

> **Important**
>
> _This endpoint, within regulatory, is used in a "different" way than what we have in the other area of ​​the system that uses "GET, POST, PUT and DELETE", in the case of regulatory, we just use GET to list the array and in POST , we return the "complete array" (modified) and the backend identifies what is "change", "what is new" and what should be "removed"_

</details>

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Offering Details > Details**

![transfer-agent-section--offering-details--details--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/669d2d64-1198-4b12-aa0a-de2fda0f3771)

| **Label**                                   | **Variable**                  | **Observations**                                                                                                       | **Regulation**          |
| ------------------------------------------- | ----------------------------- | ---------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| Private Label URL                           | `private_label_url `          | **Important:** data passed by BE (Backend), not editable (data external to the standard JSON returned by the endpoint) | **RegA+** and **RegCF** |
| What tier is your RegA offering?            | `offering_tier`               | -                                                                                                                      | **RegA+** and **RegCF** |
| Invest Page URL                             | `invest_page_url `            | -                                                                                                                      | **RegA+** and **RegCF** |
| Does your URL have an SSL certificate?      | `has_ssl_certificate `        | Options: `SSL_OPTIONS`                                                                                                 | **RegA+** and **RegCF** |
| Raise Amount                                | `raise_amount`                | -                                                                                                                      | **RegA+** and **RegCF** |
| Pre-Money Valuation                         | `pre_money_valuation `        | -                                                                                                                      | **RegA+** and **RegCF** |
| Type of Offering                            | `type_of_offering`            | Options: `OFFERING_TYPES`                                                                                              | **RegA+** and **RegCF** |
| Security Type                               | `security_type`               | Options: `SECURITY_TYPES`                                                                                              | **RegA+** and **RegCF** |
| Select Type of Round                        | `type_of_round`               | Options: `TYPE_OF_ROUNDING`                                                                                            | **RegA+** and **RegCF** |
| Recurring Investment                        | `recurring_investment`        | Options: `RECURRING_OPTIONS`                                                                                           | **RegA+** and **RegCF** |
| Fractionalize                               | `fractionalize`               | Options: `FRACTIONALIZE_OPTIONS`                                                                                       | **RegA+** and **RegCF** |
| Price Per                                   | `price_per`                   | -                                                                                                                      | **RegA+** and **RegCF** |
| Min Investment                              | `min_investment`              | -                                                                                                                      | **RegA+** and **RegCF** |
| What decimal point would you like?          | `decimal_point_preference`    | -                                                                                                                      | **RegA+** and **RegCF** |
| Revenue Share                               | `revenue_share`               | Options: `true` or `false` (switch input)                                                                              | **RegA+** and **RegCF** |
| Revenue Percent                             | `revenue_percent`             | -                                                                                                                      | **RegA+** and **RegCF** |
| Select Type                                 | `revenue_type`                | -                                                                                                                      | **RegA+** and **RegCF** |
| Dividend                                    | `dividend`                    | Options: `true` or `false` (switch input)                                                                              | **RegA+** and **RegCF** |
| Dividen Percent                             | `dividend_percent`            | -                                                                                                                      | **RegA+** and **RegCF** |
| Select Type                                 | `dividend_type`               | -                                                                                                                      | **RegA+** and **RegCF** |
| Warrants                                    | `warrants`                    | Options: `true` or `false` (switch input)                                                                              | **RegA+** and **RegCF** |
| Type of Warrant                             | `type_of_warrant`             | If `warrants` is true, Options: `WARRANT_OPTIONS`                                                                      | **RegA+** and **RegCF** |
| Price Per Warrant                           | `price_per_warrant`           | If `warrants` is true                                                                                                  | **RegA+** and **RegCF** |
| Term of Warrants in Months                  | `term_of_warrants_in_months ` | If `warrants` is true                                                                                                  | **RegA+** and **RegCF** |
| Selling Shareholders                        | `selling_shareholders`        | -                                                                                                                      | **RegA+** and **RegCF** |
| Min Amount Raise                            | `min_amount_raise`            | -                                                                                                                      | **RegA+** and **RegCF** |
| Min Amount of Shares                        | `min_amount_shares`           | -                                                                                                                      | **RegA+** and **RegCF** |
| Min Amount of Shareholders                  | `min_amount_shareholders`     | -                                                                                                                      | **RegA+** and **RegCF** |
| Do you have a subscription agreement ready? | `has_subscription_agreement ` | Options: `Yes` or `No`                                                                                                 | **RegA+** and **RegCF** |

OPTIONS:

```json
{
  "SSL_OPTIONS": [
    { "label": "Yes", "value": "yes" },
    { "label": "No", "value": "no" }
  ],
  "OFFERING_TYPES": [
    { "label": "Equity", "value": "Equity" },
    { "label": "Debt", "value": "Debt" },
    { "label": "Digital Securities", "value": "Digital Securities" },
    { "label": "Security Token", "value": "Security Token" },
    { "label": "SAFE", "value": "SAFE" },
    { "label": "Promissory Note", "value": "Promissory Note" },
    { "label": "Convertible Debenture", "value": "Convertible Debenture" },
    { "label": "Funds", "value": "Funds" },
    { "label": "Flow Through", "value": "Flow Through" }
  ],
  "SECURITY_TYPES": [
    { "label": "Common Shares", "value": "Common" },
    { "label": "Preferred Shares", "value": "Preferred" },
    { "label": "Class A", "value": "Class A" },
    { "label": "Class B", "value": "Class B" },
    { "label": "Class C", "value": "Class C" }
  ],
  "TYPE_OF_ROUNDING": [
    { "label": "Round Up", "value": "Round Up" },
    { "label": "Round Down", "value": "Round Down" }
  ],
  "RECURRING_OPTIONS": [
    { "label": "Daily", "value": "daily" },
    { "label": "Weekly", "value": "weekly" },
    { "label": "Monthly", "value": "monthly" },
    { "label": "Quarterly", "value": "quarterly" },
    { "label": "Annually", "value": "annually" },
    { "label": "None", "value": "none" }
  ],
  "FRACTIONALIZE_OPTIONS": [
    { "label": "Yes", "value": "yes" },
    { "label": "No", "value": "no" }
  ],
  "WARRANT_OPTIONS": [
    { "label": "Full Warrant", "value": "full_warrant" },
    { "label": "Half Warrant", "value": "half_warrant" },
    { "label": "None", "value": "none" }
  ]
}
```

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                        | **Upload String**           | **Observations**                         | **Regulation** |
| -------------------------------- | --------------------------- | ---------------------------------------- | -------------- |
| Please attach in the field below | `od.subscription_agreement` | If `has_subscription_agreement ` is true | **RegA+**      |

</details>

### Bonus and Perks (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Offering Details > Bonus and Perks**

![transfer-agent-section--offering-details--bonus-and-perks--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/4874be8c-0edf-42dd-9793-ce56f500eacf)

| **Label**                                          | **Variable**          | **Observations**                                                                                                                                                                | **Regulation**          |
| -------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------- |
| Tier Form > Tier Number                            | `tier_number`         | _I didn't use this field, because "as FE manages the array before submitting, I end up not being able to use this id that is generated by BE"_                                  | **RegA+** and **RegCF** |
| Tier Form > Type                                   | `tier_type`           | Options: `amount`, `time_period` or `other`                                                                                                                                     | **RegA+** and **RegCF** |
| Tier Form > Custom                                 | `tier_custom`         | **Important:** this input only exists when you select the option `other` in the `tier_type` input and selecting `other` hides the other fields: `tier_specify` and `tier_value` | **RegA+** and **RegCF** |
| Tier Form > Specify                                | `tier_specify`        | Options: `less`, `between` or `over`                                                                                                                                            | **RegA+** and **RegCF** |
| Tier Form > Value                                  | `tier_value`          | -                                                                                                                                                                               | **RegA+** and **RegCF** |
| Tier Form > Value 2                                | `tier_value_2`        | **Important:** this value only exists when you select the option `between` in the `tier_specify` input                                                                          | **RegA+** and **RegCF** |
| Tier Form > Bonus Shares (toggle) _local variable_ | `enable_bonus_shares` | Options: `true` or `false` (switch input)                                                                                                                                       | **RegA+** and **RegCF** |
| Tier Form > Bonus Shares (type)                    | `bonus_type`          | Options: `percentage`(%) or `fixed_amount`($)                                                                                                                                   | **RegA+** and **RegCF** |
| Tier Form > Bonus Shares (value)                   | `bonus_value`         | -                                                                                                                                                                               | **RegA+** and **RegCF** |
| Tier Form > Perks (toggle) _local variable_        | `enable_perks`        | Options: `true` or `false` (switch input)                                                                                                                                       | **RegA+** and **RegCF** |
| Tier Form > Perks (array)                          | `perks`               | _here we store an array of "string":_ `['perk1', 'perk2']`                                                                                                                      | **RegA+** and **RegCF** |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Payment Option (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Offering Details > Payment Option**

![transfer-agent-section--offering-details--payment-options--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/bbb44553-29d5-43b0-a964-4f37821da408)

![transfer-agent-section--offering-details--payment-options--rega2](https://github.com/wesley-koreconx/Documentation/assets/113906987/b49607cb-22b8-419f-b609-707e5ef02142)

| **Label**                                                                                                                                           | **Variable**                                | **Observations**                                           | **Regulation**          |
| --------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- | ---------------------------------------------------------- | ----------------------- |
| Credit Card > _Local variable to manage whether the card is in "edit" or "view" mode_                                                               | `payment_credit_card.is_editing`            | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| Credit Card > Accepting (toggle)                                                                                                                    | `payment_credit_card.accepting_toggle`      | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Credit Card > Processor Fee (value)                                                                                                                 | `payment_credit_card.processor_fee_value`   | **Important:** this value is type fixed `percentage` (%)   | **RegA+** and **RegCF** |
| Credit Card > Investor Fee (toggle)                                                                                                                 | `payment_credit_card.investor_fee_toggle`   | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Credit Card > Investor Fee (type)                                                                                                                   | `payment_credit_card.investor_fee_type`     | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| Credit Card > Investor Fee (value)                                                                                                                  | `payment_credit_card.investor_fee_value`    | -                                                          | **RegA+** and **RegCF** |
| ACH > _Local variable to manage whether the card is in "edit" or "view" mode_                                                                       | `payment_ach.is_editing`                    | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| ACH > Accepting (toggle)                                                                                                                            | `payment_ach.accepting_toggle`              | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| ACH > Processor Fee (type)                                                                                                                          | `payment_ach.processor_fee_value`           | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| ACH > Processor Fee (value)                                                                                                                         | `payment_ach.processor_fee_value`           | -                                                          | **RegA+** and **RegCF** |
| ACH > Investor Fee (toggle)                                                                                                                         | `payment_ach.investor_fee_toggle`           | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| ACH > Investor Fee (type)                                                                                                                           | `payment_ach.investor_fee_type`             | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| ACH > Investor Fee (value)                                                                                                                          | `payment_ach.investor_fee_value`            | -                                                          | **RegA+** and **RegCF** |
| EFT > _Local variable to manage whether the card is in "edit" or "view" mode_                                                                       | `payment_eft.is_editing`                    | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| EFT > Accepting (toggle)                                                                                                                            | `payment_eft.accepting_toggle`              | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| EFT > Processor Fee (type)                                                                                                                          | `payment_eft.processor_fee_value`           | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| EFT > Processor Fee (value)                                                                                                                         | `payment_eft.processor_fee_value`           | -                                                          | **RegA+** and **RegCF** |
| EFT > Investor Fee (toggle)                                                                                                                         | `payment_eft.investor_fee_toggle`           | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| EFT > Investor Fee (type)                                                                                                                           | `payment_eft.investor_fee_type`             | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| EFT > Investor Fee (value)                                                                                                                          | `payment_eft.investor_fee_value`            | -                                                          | **RegA+** and **RegCF** |
| Wire Transfer > _Local variable to manage whether the card is in "edit" or "view" mode_                                                             | `payment_wire_transfer.is_editing`          | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| Wire Transfer > Accepting (toggle)                                                                                                                  | `payment_wire_transfer.accepting_toggle`    | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Wire Transfer > Processor Fee (value)                                                                                                               | `payment_wire_transfer.processor_fee_value` | **Important:** this value is type fixed `fixed_amount` ($) | **RegA+** and **RegCF** |
| Wire Transfer > Investor Fee (toggle)                                                                                                               | `payment_wire_transfer.investor_fee_toggle` | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Wire Transfer > Investor Fee (type)                                                                                                                 | `payment_wire_transfer.investor_fee_type`   | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| Wire Transfer > Investor Fee (value)                                                                                                                | `payment_wire_transfer.investor_fee_value`  | -                                                          | **RegA+** and **RegCF** |
| Crypto > _Local variable to manage whether the card is in "edit" or "view" mode_                                                                    | `payment_crypto.is_editing`                 | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| Crypto > Accepting (toggle)                                                                                                                         | `payment_crypto.accepting_toggle`           | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| TapGoIRA > _Local variable to manage whether the card is in "edit" or "view" mode_                                                                  | `payment_tapgoira.is_editing`               | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| TapGoIRA > Accepting (toggle)                                                                                                                       | `payment_tapgoira.accepting_toggle`         | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| TapGoIRA > Investor Fee (value)                                                                                                                     | `payment_tapgoira.investor_fee_value`       | **Important:** this value is type fixed `fixed_amount` ($) | **RegA+** and **RegCF** |
| IRA > _Local variable to manage whether the card is in "edit" or "view" mode_                                                                       | `payment_ira.is_editing`                    | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| IRA > Accepting (toggle)                                                                                                                            | `payment_ira.accepting_toggle`              | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Mail in Check > _Local variable to manage whether the card is in "edit" or "view" mode_                                                             | `payment_mail_in_check.is_editing`          | Options: `true` or `false` _(local variable)_              | **RegA+** and **RegCF** |
| Mail in Check > Accepting (toggle)                                                                                                                  | `payment_mail_in_check.accepting_toggle`    | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Mail in Check > Processor Fee (value)                                                                                                               | `payment_mail_in_check.processor_fee_value` | **Important:** this value is type fixed `fixed_amount` ($) | **RegA+** and **RegCF** |
| Mail in Check > Investor Fee (toggle)                                                                                                               | `payment_mail_in_check.investor_fee_toggle` | Options: `true` or `false` (switch input)                  | **RegA+** and **RegCF** |
| Mail in Check > Investor Fee (type)                                                                                                                 | `payment_mail_in_check.investor_fee_type`   | Options: `percentage`(%) or `fixed_amount`($)              | **RegA+** and **RegCF** |
| Mail in Check > Investor Fee (value)                                                                                                                | `payment_mail_in_check.investor_fee_value`  | -                                                          | **RegA+** and **RegCF** |
| Mail in Check > Address to                                                                                                                          | `payment_mail_in_check.address_to`          | -                                                          | **RegA+** and **RegCF** |
| Are you charging a payment fee?                                                                                                                     | `charging_a_payment_fee`                    | -                                                          | **RegA+** and **RegCF** |
| Provide details of the FEE schedule for each of the payment methods and SEC link to the Form 1 that indicates these fees to be charged to investors | `fee_schedule_details`                      | Options: `Yes` or `No`                                     | **RegA+** and **RegCF** |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

OPTIONS:

```json
{
  "PAYMENT_TYPE_OPTIONS": [
    {
      "label": "",
      "value": ""
    },
    {
      "label": "Percentage",
      "value": "percentage"
    },
    {
      "label": "Fixed Amount",
      "value": "fixed_amount"
    }
  ],
  "TIERS_TYPE_OPTIONS": [
    {
      "label": "Select",
      "value": null
    },
    {
      "label": "Amount",
      "value": "amount"
    },
    {
      "label": "Time Period",
      "value": "time_period"
    },
    {
      "label": "Other",
      "value": "other"
    }
  ],
  "TIERS_TYPE_SPECIFY_OPTIONS": [
    {
      "label": "Select",
      "value": null
    },
    {
      "label": "Less",
      "value": "less"
    },
    {
      "label": "Between",
      "value": "between"
    },
    {
      "label": "Over",
      "value": "over"
    }
  ]
}
```

</details>

---

## Historical, CapTable (Modal)

### General (Tab) // modal without tabs

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/historical-captable/${listingId}
```

#### **Payload** :

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "number",
    "general": {
      "class_of_shares": "string[]",
      "authorized_shares": "string",
      "issued_shares": "string",
      "outstanding_shares": "string",
      "shareholders_in_company": "string",
      "shareholders": "boolean | null",
      "options": "boolean",
      "warrants": "boolean",
      "loans": "boolean",
      "debentures": "boolean",
      "notes": "boolean",
      "safe": "boolean",
      "transfer_agent": "boolean",
      "number_of_transfer_agent": "string"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/historical-captable
```

#### **Payload**:

```json
{
  "tbllisting_id": "number",
  "general": {
    "class_of_shares": "string[]",
    "authorized_shares": "string",
    "issued_shares": "string",
    "outstanding_shares": "string",
    "shareholders_in_company": "string",
    "shareholders": "boolean | null",
    "options": "boolean",
    "warrants": "boolean",
    "loans": "boolean",
    "debentures": "boolean",
    "notes": "boolean",
    "safe": "boolean",
    "transfer_agent": "boolean",
    "number_of_transfer_agent": "string"
  }
}
```

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Historical, CapTable**
![transfer-agent-section--historical-captable--general--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/8398f22e-70f5-4d0e-b2ba-00a1e8b8ad00)

| **Label**                                                 | **Variable**               | **Observations**                         | **Regulation**          |
| --------------------------------------------------------- | -------------------------- | ---------------------------------------- | ----------------------- |
| Authorized Class of Shares                                | `class_of_shares`          | -                                        | **RegA+** and **RegCF** |
| Number of Authorized Shares                               | `authorized_shares`        | -                                        | **RegA+** and **RegCF** |
| Number of Issued Shares                                   | `issued_shares`            | -                                        | **RegA+** and **RegCF** |
| Total number of shares currently issued and outstanding   | `outstanding_shares`       | -                                        | **RegA+** and **RegCF** |
| How many current shareholders in the company?             | `shareholders_in_company`  | -                                        | **RegA+** and **RegCF** |
| Did you Issue share certificates to current shareholders? | `shareholders`             | Options: `Yes`, `No` or `Not Applicable` | **RegA+** and **RegCF** |
| Have you issued any options?                              | `options`                  | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Have you issued any warrants?                             | `warrants`                 | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Does the company have any loans outstanding?              | `loans`                    | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Does the company have any debentures outstanding?         | `debentures`               | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Does the company have any notes outstanding?              | `notes`                    | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Does the company have any SAFE outstanding?               | `safe`                     | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Does your company currently have a transfer agent?        | `transfer_agent`           | Options: `Yes` or `No`                   | **RegA+** and **RegCF** |
| Please provide the name of the transfer agent             | `number_of_transfer_agent` | If `transfer_agent` is true              | **RegA+** and **RegCF** |

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

## People in the Company (Modal)

### General (Tab) // modal without tabs

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > People in the Company**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

# Auditor Section (Section)

![regulatory-auditor-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/89af0202-8838-45e3-9dde-31b368f0f8e3)

## Company Information (Modal)

HERE!!!!

> !!NOT INTEGRATED YET!!

### CapTable Overview (Tab)

Same request used in [CapTable Overview](#captable-overview-tab) from "Legal Section > Company Information > CapTable Overview"

### Documents 1 (Tab)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/custom-fields/${listing_id}
```

#### **Payload**:

```json
{
  "data": {
    "id": "number",
    "tbllisting_id": "string",
    "documents": {
      // Documents 1
      "tax_identification_number_does_not_apply": "boolean",
      "tax_identification_number_does_not_apply_justification": "string | null",

      "certificate_of_formation_does_not_apply": "boolean",
      "certificate_of_formation_does_not_apply_justification": "string | null",

      "corporate_resolutions_does_not_apply": "boolean",
      "corporate_resolutions_does_not_apply_justification": "string | null",

      "partnership_agreement_does_not_apply": "boolean",
      "partnership_agreement_does_not_apply_justification": "string | null",

      "list_of_beneficial_owners_does_not_apply": "boolean",
      "list_of_beneficial_owners_does_not_apply_justification": "string | null",

      "list_of_affiliates_does_not_apply": "boolean",
      "list_of_affiliates_does_not_apply_justification": "string | null",

      // Documents 2
      "pep_disclosures_does_not_apply": "boolean",
      "pep_disclosures_does_not_apply_justification": "string | null",

      "aml_policy_statement_does_not_apply": "boolean",
      "aml_policy_statement_does_not_apply_justification": "string | null",

      "previous_offering_filing_does_not_apply": "boolean",
      "previous_offering_filing_does_not_apply_justification": "string | null",

      "private_placement_memorandum_does_not_apply": "boolean",
      "private_placement_memorandum_does_not_apply_justification": "string | null",

      "list_of_material_third_party_service_providers_does_not_apply": "boolean",
      "list_of_material_third_party_service_providers_does_not_apply_justification": "string | null",

      "information_on_any_pending_or_recent_legal_does_not_apply": "boolean",
      "information_on_any_pending_or_recent_legal_does_not_apply_justification": "string | null",

      "information_on_any_recent_and_or_pending_does_not_apply": "boolean",
      "information_on_any_recent_and_or_pending_does_not_apply_justification": "string | null"
    }
  }
}
```

#### **POST**:

```plaintext
/api/dealroom/draft-pending/regulatory/company-information/custom-fields
```

#### **Payload**:

```json
{
  "tbllisting_id": "number",
  "documents": {
    // Documents 1
    "tax_identification_number_does_not_apply": "boolean",
    "tax_identification_number_does_not_apply_justification": "string | null",

    "certificate_of_formation_does_not_apply": "boolean",
    "certificate_of_formation_does_not_apply_justification": "string | null",

    "corporate_resolutions_does_not_apply": "boolean",
    "corporate_resolutions_does_not_apply_justification": "string | null",

    "partnership_agreement_does_not_apply": "boolean",
    "partnership_agreement_does_not_apply_justification": "string | null",

    "list_of_beneficial_owners_does_not_apply": "boolean",
    "list_of_beneficial_owners_does_not_apply_justification": "string | null",

    "list_of_affiliates_does_not_apply": "boolean",
    "list_of_affiliates_does_not_apply_justification": "string | null",

    // Documents 2
    "pep_disclosures_does_not_apply": "boolean",
    "pep_disclosures_does_not_apply_justification": "string | null",

    "aml_policy_statement_does_not_apply": "boolean",
    "aml_policy_statement_does_not_apply_justification": "string | null",

    "previous_offering_filing_does_not_apply": "boolean",
    "previous_offering_filing_does_not_apply_justification": "string | null",

    "private_placement_memorandum_does_not_apply": "boolean",
    "private_placement_memorandum_does_not_apply_justification": "string | null",

    "list_of_material_third_party_service_providers_does_not_apply": "boolean",
    "list_of_material_third_party_service_providers_does_not_apply_justification": "string | null",

    "information_on_any_pending_or_recent_legal_does_not_apply": "boolean",
    "information_on_any_pending_or_recent_legal_does_not_apply_justification": "string | null",

    "information_on_any_recent_and_or_pending_does_not_apply": "boolean",
    "information_on_any_recent_and_or_pending_does_not_apply_justification": "string | null"
  }
}
```

</details>

<details open>
<summary>Labels and Variables</summary>

**Auditor Section > Company Information > Documents 1**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                               | **Upload String**              | **Observations** | **Regulation**         |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------- | ---------------------- |
| Tax Identification number of the entity (certified on IRS form W9/W8bene suite)                                         | `ci.tax_identification_number` | -                | **RegA** and **RegCF** |
| Certificate of Formation/Incorporation/Limited partnership                                                              | `ci.certificate_of_formation`  | -                | **RegA** and **RegCF** |
| Corporate resolutions/certificate of incumbency/director resolution/minutes                                             | `ci.corporate_resolutions`     | -                | **RegA** and **RegCF** |
| Partnership agreement/LLC Agreement/Bylaws/ Articles & Memo. of Association                                             | `ci.partnership_agreement`     | -                | **RegA** and **RegCF** |
| List of Beneficial owners (shareholders) of the firm with 25% or greater ownership, validgovernment-issued IDs for each | `ci.list_of_beneficial_owners` | -                | **RegA** and **RegCF** |
| List of Affiliates/ organizational chart/ownership structure                                                            | `ci.list_of_affiliates`        | -                | **RegA** and **RegCF** |

_does not have uploads_

</details>

### Documents 2 (Tab)

Same request used in [Company Information > Documents 1](#documents-1-tab-3) from "Auditor Section > Company Information > Documents 1"

<details open>
<summary>Labels and Variables</summary>

**Auditor Section > Company Information > Documents 2**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                 | **Upload String**                                   | **Observations** | **Regulation**         |
| ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------- | ---------------------- |
| PEP disclosures - please advise if there are any politically exposed persons affiliated with the company                  | `ci.pep_disclosures`                                | -                | **RegA** and **RegCF** |
| AML policy statement (if applicable)                                                                                      | `ci.aml_policy_statement`                           | -                | **RegA** and **RegCF** |
| Previous Offering Filing(s) i.e., Edgar Links (if applicable)                                                             | `ci.previous_offering_filing`                       | -                | **RegA** and **RegCF** |
| Private Placement Memorandum ("PPM") or equivalents or any other investor marketin gmaterials and Subscriptions Agreement | `ci.private_placement_memorandum`                   | -                | **RegA** and **RegCF** |
| List of Material Third Party Service Providers; accountant, auditor, legal counsel etc.                                   | `ci.list_of_material_third_party_service_providers` | -                | **RegA** and **RegCF** |
| Information on any pending or recent legal proceedings/lawsuits that may be uncovered during background check             | `ci.information_on_any_pending_or_recent_legal`     | -                | **RegA** and **RegCF** |
| Information on ANY recent and/or pending litigation or regulatory (i.e., SEC, CTFC) inquiries or litigation               | `ci.information_on_any_recent_and_or_pending`       | -                | **RegA** and **RegCF** |

_does not have uploads_

</details>

---

## People in the Company (Modal)

### People Details (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > People in the Company > People Details**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                | **Upload String**                 | **Observations** | **Regulation**         |
| -------------------------------------------------------------------------------------------------------- | --------------------------------- | ---------------- | ---------------------- |
| List of Principals/Executives of the firm, valid government issued IDs for each                          | `pbc.principals_ids`              | -                | **RegA** and **RegCF** |
| List of Affiliates/organizational chart/ownership structure                                              | `pbc.affiliates_structure_chart`  | -                | **RegA** and **RegCF** |
| PEP disclosures - please advise if there are any politically exposed persons affiliated with the company | `pbc.pep_affiliation_disclosures` | -                | **RegA** and **RegCF** |
| Completed CrowdCheck Bad Actor Affirmation and Certification form                                        | `pbc.crowdcheck_certification`    | -                | **RegA** and **RegCF** |

_does not have uploads_

</details>

### Documents (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > People in the Company > Documents**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

## Offering Details (Modal)

### Details (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Offering Details > Details**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Bonus and Perks (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Offering Details > Bonus and Perks**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Payment Option (Tab)

<details open>
<summary>Labels and Variables</summary>

**Transfer Agent Section > Offering Details > Payment Option**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

## Financials (Modal)

Same request used in [Financial Information](#financial-information-modal) from "Legal Section > Financial Information"

### General (Tab) // modal without tabs

<details open>
<summary>Labels and Variables</summary>

**Broker-Dealer Section > Financial**
![auditor-section--financial--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/09d94739-a807-4e94-897e-ba007a64de83)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

# Broker-Dealer Section (Section)

![regulatory-broker-dealer-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/48c12062-44b6-475b-8115-8c405d72a0cb)

## Company Information (Modal)

### CapTable Overview (Tab)

Same request used in [CapTable Overview](#captable-overview-tab) from "Legal Section > Company Information > CapTable Overview"

### Documents 1 (Tab)

Same request used in [Company Information > Documents 1](#documents-1-tab-3) from "Auditor Section > Company Information > Documents 1"<details open>

<summary>Labels and Variables</summary>

**Broker-Dealer Section > Company Information > Documents 1**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                               | **Upload String**              | **Observations** | **Regulation**         |
| ----------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ---------------- | ---------------------- |
| Tax Identification number of the entity (certified on IRS form W9/W8bene suite)                                         | `ci.tax_identification_number` | -                | **RegA** and **RegCF** |
| Certificate of Formation/Incorporation/Limited partnership                                                              | `ci.certificate_of_formation`  | -                | **RegA** and **RegCF** |
| Corporate resolutions/certificate of incumbency/director resolution/minutes                                             | `ci.corporate_resolutions`     | -                | **RegA** and **RegCF** |
| Partnership agreement/LLC Agreement/Bylaws/ Articles & Memo. of Association                                             | `ci.partnership_agreement`     | -                | **RegA** and **RegCF** |
| List of Beneficial owners (shareholders) of the firm with 25% or greater ownership, validgovernment-issued IDs for each | `ci.list_of_beneficial_owners` | -                | **RegA** and **RegCF** |
| List of Affiliates/ organizational chart/ownership structure                                                            | `ci.list_of_affiliates`        | -                | **RegA** and **RegCF** |

_does not have uploads_

</details>

### Documents 2 (Tab)

Same request used in [Company Information > Documents 1](#documents-1-tab-3) from "Auditor Section > Company Information > Documents 1"

<details open>
<summary>Labels and Variables</summary>

**Broker-Dealer Section > Company Information > Documents 2**
URL?

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                                                                                                 | **Upload String**                                   | **Observations** | **Regulation**         |
| ------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- | ---------------- | ---------------------- |
| PEP disclosures - please advise if there are any politically exposed persons affiliated with the company                  | `ci.pep_disclosures`                                | -                | **RegA** and **RegCF** |
| AML policy statement (if applicable)                                                                                      | `ci.aml_policy_statement`                           | -                | **RegA** and **RegCF** |
| Previous Offering Filing(s) i.e., Edgar Links (if applicable)                                                             | `ci.previous_offering_filing`                       | -                | **RegA** and **RegCF** |
| Private Placement Memorandum ("PPM") or equivalents or any other investor marketin gmaterials and Subscriptions Agreement | `ci.private_placement_memorandum`                   | -                | **RegA** and **RegCF** |
| List of Material Third Party Service Providers; accountant, auditor, legal counsel etc.                                   | `ci.list_of_material_third_party_service_providers` | -                | **RegA** and **RegCF** |
| Information on any pending or recent legal proceedings/lawsuits that may be uncovered during background check             | `ci.information_on_any_pending_or_recent_legal`     | -                | **RegA** and **RegCF** |
| Information on ANY recent and/or pending litigation or regulatory (i.e., SEC, CTFC) inquiries or litigation               | `ci.information_on_any_recent_and_or_pending`       | -                | **RegA** and **RegCF** |

_does not have uploads_

</details>

---

## People in the Company (Modal)

### People Details (Tab)

<details open>
<summary>Labels and Variables</summary>

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Documents (Tab)

<details open>
<summary>Labels and Variables</summary>

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

## Offering Details (Modal)

### Details (Tab)

<details open>
<summary>Labels and Variables</summary>

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Bonus and Perks (Tab)

<details open>
<summary>Labels and Variables</summary>

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

### Payment Option (Tab)

<details open>
<summary>Labels and Variables</summary>

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

## Financials (Modal)

Same request used in [Financial Information](#financial-information-modal) from "Legal Section > Financial Information"

### General (Tab) // modal without tabs

<details open>
<summary>Labels and Variables</summary>

**Broker-Dealer Section > Financial**
![broker-dealer-section--financial--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/65e3df09-89ce-4c4e-b8ea-039efdc5a0aa)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |

_does not have uploads_

</details>

---

# Documents (Section)

![documents-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/c69b2ad1-63f2-4364-8a40-1a2aa2e3d357)

## Regulatory Documents

Same request used in [Upload Files (Endpoint)](#upload-files-endpoint)

<details open>
<summary>Labels and Variables</summary>

**Documents > Regulatory Documents**

RegA+:
![documents-section--regulatory-documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/50c93942-bfa0-43db-bd22-bbdd4e7a26e3)

RegCF:
![documents-section--regulatory-documents--regcf](https://github.com/wesley-koreconx/Documentation/assets/113906987/3e3ea4f8-375d-4e6d-9b88-5ad0fa450a69)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label** | **Upload String** | **Observations** | **Regulation** |
| --------- | ----------------- | ---------------- | -------------- |
| Form 1A   | `rd.form1a`       | -                | **RegA+**      |
| Form C    | `rd.formc`        | -                | **RegCF**      |
| Form D    | `rd.formd`        | -                | **RegD**       |

_does not have uploads_

</details>

## Offering Documents

Same request used in [Upload Files (Endpoint)](#upload-files-endpoint)

<details open>
<summary>Labels and Variables</summary>

**Documents > Offering Documents**

RegA+:
![documents-section--offering-documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/ee51a0c4-d12a-4088-8bd4-8fbcb6409f7d)

RegCF:
![documents-section--offering-documents--regcf](https://github.com/wesley-koreconx/Documentation/assets/113906987/7a10464b-a09c-465c-a088-bca3aa19397b)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**                                | **Upload String**               | **Observations** | **Regulation**          |
| ---------------------------------------- | ------------------------------- | ---------------- | ----------------------- |
| Subscription Agreement                   | `odoc.subscription_agreement`   | -                | **RegA+** and **RegCF** |
| Subscription Monthly Recurring Agreement | `odoc.subscription_monthly`     | -                | **RegA+** and **RegCF** |
| Warrant Agreement                        | `odoc.warrant_agreement`        | -                | **RegA+** and **RegCF** |
| Broker-Dealer Agreement                  | `odoc.broker_dealer_agreement`  | -                | **RegA+** and **RegCF** |
| Escrow Agreement                         | `odoc.escrow_agreement`         | -                | **RegA+** and **RegCF** |
| Transfer Agent Agreement                 | `odoc.transfer_agent_agreement` | -                | **RegA+** and **RegCF** |

_does not have uploads_

</details>

## Business Documents

Same request used in [Upload Files (Endpoint)](#upload-files-endpoint)

</details>

<details open>
<summary>Labels and Variables</summary>

**Documents > Business Documents**

RegA+:
![documents-section--business-documents--rega](https://github.com/wesley-koreconx/Documentation/assets/113906987/f0f05334-4d34-4a11-9f10-8f2f212f34b3)

RegCF:
![documents-section--business-documents--regcf](https://github.com/wesley-koreconx/Documentation/assets/113906987/8ca0c9b4-2e43-4a20-953d-1f66b9a53dff)

| **Label** | **Variable** | **Observations** | **Regulation** |
| --------- | ------------ | ---------------- | -------------- |

_does not have variables_

**File upload strings** ([Upload Files (Endpoint)](#upload-files-endpoint)):

| **Label**             | **Upload String**          | **Observations** | **Regulation**          |
| --------------------- | -------------------------- | ---------------- | ----------------------- |
| Business Plan         | `bd.business_plan`         | -                | **RegA+** and **RegCF** |
| Executive Summary     | `bd.executive_summary`     | -                | **RegA+** and **RegCF** |
| Financial Statements  | `bd.financial_statements`  | -                | **RegA+** and **RegCF** |
| Investor Presentation | `bd.investor_presentation` | -                | **RegA+** and **RegCF** |

_does not have uploads_

</details>

---

# SEC Fillings (Section)

> !!NOT INTEGRATED YET!!

![sec-filings-section](https://github.com/wesley-koreconx/Documentation/assets/113906987/d1165cde-8ac3-44cf-b89f-cc42fdfb572a)

<details open>
<summary>Request and Response (Integration API)</summary>

#### **GET**:

```plaintext

```

#### **Payload**:

```json
{}
```

#### **POST**:

```plaintext

```

#### **Payload**:

```json
{}
```

</details>
