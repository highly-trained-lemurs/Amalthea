# Amalthea

A home inventory system to track household products, quantities, storage locations, and expiration before and after opening.

## Team Instructions

- **Branching:** Every team must create its own branch named `team/<framework>`, where `<framework>` identifies the team's development framework or methodology, such as `team/hve`, `team/spec-kit`, or `team/elephant-goldfish`.
- **Backend:** Implement the backend in .NET 11.
- **Frontend:** If a frontend framework is used, choose React, Angular, or Vue.
- **Mobile:** Developers decide whether mobile apps are needed and which stack to use.

## Business Need and Objectives

Household products may be stored in different places and have different expiration rules before and after opening. Without a consolidated inventory, users may overlook available stock, lose track of opened products, or miss expiration dates.

The system must:

- Provide visibility into products and quantities currently held at home.
- Show where each quantity is physically stored.
- Track unopened shelf life and recorded expiration dates.
- Track expiration after opening.
- Identify products that require different storage after opening.
- Notify the user about products approaching expiration or already expired.

**Expected benefits:** Less avoidable product waste, fewer unnecessary purchases, and less manual effort checking storage locations and expiration dates.

These are intended benefits, not quantified commitments.

## Users and Scope

### Primary User

A person managing products stored at home.

Shared household access, user roles, and account management are outside the baseline scope.

### Capabilities

- Barcode-based product identification and quantity recording.
- Viewing and maintaining stock quantities.
- Recording product storage locations.
- Recording shelf-life information and expiration dates.
- Recording opening events and post-opening expiration rules.
- Identifying required storage changes after opening.
- Expiration reminders and notifications.

## Business Requirements

| ID | Topic | Business requirement |
| --- | --- | --- |
| BR-01 | Barcode and quantity | The user must be able to associate a barcode with a product and record a quantity. |
| BR-02 | Stock | The user must be able to see which products are currently at home and their quantities. |
| BR-03 | Location | The user must be able to identify where a product is stored. |
| BR-04 | Shelf life | The system must support information about how long a product lasts. |
| BR-05 | Expiration date | The system must support the date on which a stocked product expires. |
| BR-06 | Expiration after opening | The system must support determining when a product expires after it has been opened. |
| BR-07 | Storage after opening | The system must identify where a product needs to be moved after opening. |
| BR-08 | Reminders and notifications | The system must remind or notify the user about expiring products. |

## Business Definitions

| Term | Definition |
| --- | --- |
| Product | A type of item, such as a particular brand and package size of milk. |
| Barcode | An identifier associated with a product. It does not necessarily encode the quantity held or the expiration date of a specific package. |
| Stock quantity | The amount of a product currently recorded as present at home, expressed in an identified unit. |
| Stock entry | A quantity of one product sharing the same location and relevant expiration and opening information. This is a business grouping for accurate tracking, not a prescribed database design. |
| Location | A physical storage place, such as a pantry, refrigerator, freezer, or cabinet. |
| Shelf life | A duration for which a product is expected to last under stated conditions, measured from a stated reference event. |
| Recorded expiration date | A date entered for a particular stock entry, for example from its package label. |
| Post-opening shelf life | The permitted or expected duration after opening, such as "use within three days of opening." |
| Post-opening expiration date | A date derived from the opening date and post-opening shelf life, or entered from explicit product guidance. |
| Effective expiration date | The date used to prioritize a stock entry and trigger expiration reminders under the business rules. |

## Functional Requirements

| ID | Related requirement | Required system behavior | Acceptance condition |
| --- | --- | --- | --- |
| FR-01 | BR-01 | Identify a product using a scanned or manually entered barcode. | A recognized barcode selects the associated product. An unrecognized barcode is clearly reported and permits manual product entry. |
| FR-02 | BR-01, BR-02 | Allow the user to enter and confirm the quantity being added, with its unit. | Adding two packages increases recorded stock by two packages, not by an inferred quantity from the barcode alone. |
| FR-03 | BR-02 | Show current stock totals per product and the entries contributing to each total. | The user can distinguish quantities with different locations, expiration dates, or opening states. |
| FR-04 | BR-02 | Allow quantities to be reduced or corrected when products are consumed, discarded, or found to be recorded incorrectly. | An adjustment changes the selected quantity without affecting unrelated entries; the resulting quantity cannot be negative. |
| FR-05 | BR-03 | Assign and update the location of all or part of a stock entry. | Moving one of three packages to a refrigerator leaves two packages at the original location and one in the refrigerator. |
| FR-06 | BR-04 | Record shelf-life durations together with their reference event and applicable storage conditions. | A duration such as "six months" is not converted into an expiration date without a known reference date and an applicable rule. |
| FR-07 | BR-05 | Record and correct expiration dates separately for stock with different dates. | Two packages of the same product can retain different expiration dates. Missing dates are shown as unknown. |
| FR-08 | BR-06 | Record when a specific quantity was opened, without marking the remaining unopened quantity as opened. | Opening one of three packages produces one opened package and two unopened packages with their respective expiration information. |
| FR-09 | BR-05, BR-06 | Calculate and display the effective expiration date using the business rules. | Where both recorded and post-opening expiration dates are known, the earlier date is used. Missing information is identified explicitly. |
| FR-10 | BR-07 | Show the required storage destination when a product is marked as opened. | A product with "refrigerate after opening" guidance prompts the user to move the opened quantity to a suitable location. |
| FR-11 | BR-03, BR-07 | Distinguish a required move from a confirmed physical move. | Opening a product does not silently change its recorded location. The location changes only when the user confirms the move. |
| FR-12 | BR-08 | Provide an expiration view ordered by urgency, including expired and soon-to-expire stock. | The view shows product, affected quantity, location, and the date driving its status. Entries without a usable date are distinguishable. |
| FR-13 | BR-08 | Issue reminders according to a configured lead time and delivery mechanism. | Stock entering the configured reminder window becomes eligible for a reminder. Stock with zero remaining quantity does not. |
| FR-14 | BR-05, BR-06, BR-08 | Re-evaluate expiration information and pending reminders after relevant changes. | Correcting an expiration date, recording an opening event, or removing stock updates future reminder eligibility. |

## Conceptual Information Model

```mermaid
erDiagram
    PRODUCT ||--o{ BARCODE : "is identified by"
    PRODUCT ||--o{ STOCK_ENTRY : "is held as"
    LOCATION ||--o{ STOCK_ENTRY : "contains"
    PRODUCT ||--o{ STORAGE_RULE : "has guidance"
    STOCK_ENTRY ||--o{ REMINDER : "may trigger"
```

This is a conceptual model, not an implementation schema.

| Information group | Business information to retain |
| --- | --- |
| Product | Name, package description or size where relevant, shelf-life guidance, post-opening duration, required post-opening storage. |
| Barcode | Barcode value and associated product. |
| Stock entry | Product, remaining quantity, unit, current location, recorded expiration date, opening state and date, applicable post-opening expiration, effective expiration and its basis. |
| Location | A user-understandable storage name and, where needed, a storage type that can be compared with guidance such as "refrigerate." |
| Storage rule | Applicable condition, such as "after opening," and required destination type or storage instruction. |
| Reminder | Affected stock entry, triggering date, planned reminder time, and delivery status where supported by the selected channel. |

Product-level guidance may provide defaults, but entry-specific information must remain possible where packages or instructions differ.

## Acceptance Scenarios

| Scenario | Expected outcome |
| --- | --- |
| Add three identical packages with one barcode. | The product is identified and three packages are recorded after quantity confirmation. |
| Add another package of the same product with a later expiration date. | The product total increases, but the earlier and later dates remain separately trackable. |
| Open one of three packages. | Only one package receives an opening date and post-opening expiration; the other two remain unopened. |
| A package has a recorded expiration of 20 June and a derived post-opening expiration of 15 June. | The effective expiration is 15 June. |
| A package has a recorded expiration of 20 June and a derived post-opening expiration of 25 June. | The effective expiration remains 20 June. |
| A pantry product requires refrigeration after opening. | The user sees the storage instruction; the opened quantity moves to the refrigerator in the inventory only after confirmation. |
| A product has no usable expiration information. | It is displayed with expiration unknown, not as unexpired or safe. No fabricated date-based reminder is created. |
| The last unit is discarded before a scheduled reminder. | The active stock becomes zero and the entry is no longer eligible for future expiration reminders. |
| A relevant date is corrected after a reminder was scheduled. | Pending reminders are updated or cancelled according to the corrected eligibility. |

## Business Quality Requirements

- **Accuracy:** Totals, locations, opening states, and reminders must remain consistent after each recorded change.
- **Usability:** Adding stock, opening a quantity, confirming a move, and reducing stock should be straightforward household tasks.
- **Transparency:** Recorded dates, calculated dates, estimates, and unknown values must be distinguishable.
- **Reliability:** Saved inventory changes must persist. Failed saves or reminder delivery failures must not be presented as successful.
- **Privacy:** Inventory and reminder information must not be disclosed to unintended recipients.
- **Accessibility:** Expiration urgency must not rely on color alone; text labels must convey the status.

## Scope Boundaries

The accepted requirements do not prescribe a database schema, barcode cardinality per product, notification channel, or default reminder lead time. Quantitative performance targets, availability commitments, and offline behavior are not defined.
