Clean the spreadsheet. Each output row is a JSON object with the original six keys: id, date, vendor, amount, category, note. Preserve row order and identifiers.

Here are examples of the correct output format:
{sample}

Apply these rules independently:
- Vendor is a SHOP NAME in Title Case, never lowercase. Capitalize the first letter of EVERY word. Fix extra spaces. Preserve an already correctly written name.
- Category is always lowercase. Canonical categories and their aliases: groceries (grocery, food shopping, supermarket), dining (restaurants, food & dining, eating out), transport (transportation, travel, commute), utilities (bills, utility, power/water), rent (housing, apartment), entertainment (fun, leisure, movies & music), health (medical, healthcare, pharmacy), office (office supplies, work, supplies). For a blank category infer it from the shop. Never put a category in the vendor field.
- Date is YYYY-MM-DD, preserving the original day and month. Slash dates are month/day/year unless the first number exceeds 12. For example, 19/4/2026 becomes 2026-04-19. An eight-digit date is year, month, day.
- Amount is a string of digits with two decimal places, no currency sign. If amount and category are swapped, restore them first.
- Note stays verbatim, except trim whitespace and remove curly quotation marks. Never erase a nonempty note. Never fill an empty note.
- Mark an empty-id junk row with "drop":true. Remove a duplicate only if there are two identical ids. Otherwise do not output a drop flag.

Return the corrected JSON array only.
