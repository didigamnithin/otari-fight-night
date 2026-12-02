Normalize these transaction records. Return only a JSON array, one object per input row in the same order. Copy each id exactly. If an id is empty, return {"id":"","drop":true} for that row. Only mark a nonempty id as a duplicate if that exact id appears twice in this batch. Two payments to the same shop can be different transactions.

For every real row, start with that row's six string values. Change a cell only to apply these rules:

1. Vendor and category: look up the merchant in the directory below. Ignore casing, extra spaces, and an obvious transposition when matching. Copy its exact directory spelling and the lowercase category at the left, even if the incoming category was blank or a synonym. Do not replace one merchant with another just because they share a word.

groceries: Whole Harvest Market | Corner Grocer | Fresh Fields | Daily Pantry
dining: Blue Fork Bistro | Taco Lane | Noodle House | Sunrise Diner
transport: Metro Transit | City Cab Co | Rapid Rail | Blue Line Scooters
utilities: Northside Power | Clearwater Utility | Fiber Net | Metro Gas
rent: Maple Court Apartments | Riverside Lofts | Oak Street Property
entertainment: Starlight Cinema | Vinyl Vault | Game Den | Riverside Theater
health: Greenleaf Pharmacy | Summit Dental | Wellness Clinic | Clear Vision Optics
office: Paper Trail Supply | Desk Depot | Print Hub | Cable Depot

2. Amount: if the amount and category were swapped, recover the original numeric amount from the input category first. Remove currency signs, USD, thousands commas and spaces. Preserve the digits and write exactly two decimal places, as a JSON string. Never estimate a missing price.
3. Date: write YYYY-MM-DD. Already in that form? Copy it. For slash dates use US month/day unless the first number exceeds 12, in which case use day/month. The year 26 means 2026. For eight digits read YYYYMMDD. For dotted dates read year.month.day. Convert English month names to their month number. Pad month and day to two digits.
4. Note: an empty note stays "". Otherwise remove wrapping curly quotes, trim spaces and collapse repeated whitespace to one space. Keep its original wording and case. Never supply a plausible note.

Check the id, date digits and amount digits against the corresponding input before returning the array. No explanation or Markdown.
