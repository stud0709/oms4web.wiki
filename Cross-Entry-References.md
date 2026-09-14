# Cross-Entry References

`oms4web` lets you store field values as **dynamic references** to another entry instead of manually copying and duplicating values.

When a referenced entry is updated (for example, when updating a shared username, PIN, or parent account password), all entries referencing it reflect the new value automatically.

---

## Reference Syntax

References use an `oms4web://` URI prefix followed by a [JSONPath](https://goessner.net/articles/JsonPath/) expression evaluated against the vault:

```text
oms4web://$.[?(@.id=='<entry-id>')].username
```

### Supported Reference Targets
- `username`
- `password`
- `url`
- `notes`
- `customFields[?(@.name=='FieldName')].value`

When the entry is rendered, `oms4web` evaluates the JSONPath expression in memory.
- If the source entry exists and matches, the referenced value is displayed.
- If the target entry has been deleted or cannot be resolved, the UI displays `(invalid reference)`.
- Protected custom field references automatically inherit the protection mode of the target field.
- *Note:* Link chaining (referencing an entry that itself contains a reference) is not supported.

---

## Creating References in the UI

1. Open the card of the entry whose field you want to reference.
2. Click the **Link** icon ![](images/link.png) in the card actions to toggle **Reference Mode**.

![Reference Mode](images/linking_mode.jpg)

3. In Reference Mode, click the **Copy Reference** button ![](images/link.png) next to the desired field (URL, Username, Password, Notes, or Custom Field).
4. Edit the target entry and paste the copied reference string into the desired field.
5. Save the target entry.

---

## Finding the Source of a Reference

When inspecting an entry containing a reference:

1. Toggle **Reference Mode** on the card by clicking the **Link** icon ![](images/link.png).
2. A **Pin** icon ![](images/map-pin.png) appears next to referenced fields.
3. Click the **Pin** icon to instantly jump to the source entry. `oms4web` automatically applies a search filter with the source entry ID.

![Jump to Origin](images/jump_to_origin.jpg)
