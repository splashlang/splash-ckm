# Statistics of archetype library SPLASH-CKM

## Compilation

| Metric | Count |
| --- | --- |
| Valid archetypes | 1048 |
| Specialised archetypes | 456 |
| Client archetypes | 545 |
| Supplier archetypes | 900 |
| Total archetypes | 1051 |

## Terminology bindings

| Terminology | Archetypes |
| --- | --- |
| S | 1 |
| SNOMED_-CT | 1 |
| loinc | 46 |
| openehr | 183 |
| snomed | 143 |

## Reference model org.openehr:domain-healthcare

### Archetype metrics

| Metric | Total | Minimum | Maximum | Average |
| --- | --- | --- | --- | --- |
| Archetypable nodes | 12275 | 1 | 140 | 11 |
| Data value nodes | 12166 | 1 | 315 | 11 |
| Id-codes (semantic) | 9513 | 1 | 136 | 9 |
| Ac-codes (value-sets) | 1080 | 1 | 34 | 1 |
| At-codes (coded values) | 9232 | 1 | 250 | 8 |
| Id-code bindings | 215 | 1 | 1 | 1 |
| Ac-code bindings | 0 | 0 | 0 | 0 |
| At-code bindings | 985 | 1 | 1 | 1 |
| Total nodes | 35396 | 1 | 640 | 33 |

### RM classes: LOCATABLE

| Class | Occurrences | Archetype root | Attributes |
| --- | --- | --- | --- |
| ACTION | 37 | yes | description (13), ism_transition (16), protocol (13) |
| ACTIVITY | 10 |  | action_archetype_id (2), description (10) |
| ADDRESS | 8 | yes | details (2), name (2) |
| ADMIN_ENTRY | 10 | yes | data (8) |
| CAPABILITY | 1 |  |  |
| CLUSTER | 2094 | yes | items (795), name (12) |
| COMPOSITION | 44 | yes | category (24), content (20), context (23) |
| CONTACT | 4 |  | addresses (4) |
| ELEMENT | 7840 |  | name (10), null_flavour (8), value (5981) |
| ENTRY | 9 |  |  |
| EVALUATION | 185 | yes | data (67), protocol (64) |
| EVENT | 207 |  | data (183), state (50) |
| HISTORY | 294 |  | events (294) |
| INSTRUCTION | 26 | yes | activities (10), protocol (9) |
| INTERVAL_EVENT | 34 |  | data (26), math_function (16), state (11), width (9) |
| ITEM | 3 |  |  |
| ITEM_LIST | 3 |  | items (3) |
| ITEM_TREE | 1189 |  | items (1085) |
| OBSERVATION | 439 | yes | data (265), protocol (248), subject (1) |
| ORGANISATION | 1 | yes | contacts (1), details (1), identities (1), relationships (1) |
| PARTY_IDENTITY | 8 | yes | details (2), name (2) |
| PARTY_RELATIONSHIP | 10 |  | details (10) |
| PERSON | 2 | yes | contacts (1), details (1), identities (1), relationships (2) |
| POINT_EVENT | 135 |  | data (129), offset (6), state (49) |
| ROLE | 4 | yes | capabilities (1), contacts (1), details (2), identities (4), relationships (3) |
| SECTION | 165 | yes | items (71) |

### RM classes: DATA_VALUE

| Class | Occurrences | Archetype root | Attributes |
| --- | --- | --- | --- |
| DV_BOOLEAN | 200 |  | value (145) |
| DV_CODED_TEXT | 6613 |  | defining_code (1530) |
| DV_COUNT | 439 |  | magnitude (320) |
| DV_DATE | 58 |  |  |
| DV_DATE_TIME | 288 |  | value (1) |
| DV_DURATION | 154 |  | value (114) |
| DV_EHR_URI | 8 |  |  |
| DV_IDENTIFIER | 71 |  | issuer (1) |
| DV_INTERVAL<DV_COUNT> | 9 |  | lower (5), upper (5) |
| DV_INTERVAL<DV_DATE> | 6 |  | lower (3), upper (3) |
| DV_INTERVAL<DV_DATE_TIME> | 25 |  | lower (1), upper (1) |
| DV_INTERVAL<DV_DURATION> | 28 |  | lower (9), upper (9) |
| DV_INTERVAL<DV_QUANTITY> | 28 |  | lower (24), upper (25) |
| DV_INTERVAL<DV_TIME> | 1 |  | lower (1), upper (1) |
| DV_MULTIMEDIA | 12 |  | media_type (5) |
| DV_ORDINAL | 1187 |  | symbol (1187), value (1187) |
| DV_PARSABLE | 6 |  | formalism (1) |
| DV_PROPORTION | 77 |  | denominator (6), is_integral (24), numerator (58), precision (8), type (66) |
| DV_QUANTITY | 751 |  | magnitude (472), precision (275), property (632), units (687) |
| DV_SCALE | 14 |  | symbol (14), value (14) |
| DV_TEXT | 2177 |  | value (7) |
| DV_TIME | 4 |  |  |
| DV_URI | 79 |  | value (51) |

### RM classes: Primitive

| Class | Occurrences | Archetype root | Attributes |
| --- | --- | --- | --- |
| Boolean | 169 |  |  |
| CODE_PHRASE | 2167 |  |  |
| Integer | 5779 |  |  |
| Real | 1150 |  |  |
| String | 1445 |  |  |

### RM classes: Any

| Class | Occurrences | Archetype root | Attributes |
| --- | --- | --- | --- |
| EVENT_CONTEXT | 23 |  | other_context (23) |
| ISM_TRANSITION | 221 |  | careflow_step (160), current_state (160) |
| PARTY_RELATED | 1 |  | relationship (1) |

