---
name: product-attributes
description: Rules for structured product data such as material, dimensions, and color. Use when reviewing attributes, metafields, specs, or missing product data. Filters, titles, descriptions, and feeds all depend on this data.
---

# Product attributes

- Define one required attribute set for each product type. A T-shirt needs material, fit, and size. A lamp needs bulb type, wattage, and dimensions.
- Store attributes in structured fields, not in the description. Text inside a paragraph can't drive a filter, a feed, or a comparison.
- Give each attribute one name and one unit across the store. Add unit in the attribute name for clarity. Convert units when you display them, not in the data.
- Define each attribute using the narrowest data type that accepts all legitimate values. Prevent dirty data at the point of entry.
- Use boolean for yes/no attributes (waterproof, rechargeable).
- Use integers for whole numbers (number of drawers) and decimals for measurements that can have fractions (weight, width).
- Set minimum and maximum values and decimal precision wherever the product specification allows.
- Use a single-select list for mutually exclusive values (fit, neckline) and a multi-select list when several values can apply (materials, compatible devices).
- Use validated text for identifiers and codes that follow a known format. Preserve leading zeros.
- Allow unrestricted free text only when no more specific data type can represent the attribute.
- Store numbers as numbers. Keep units, qualifiers, and formatting out of the numeric value.
- For every unnecessarily broad data type, propose a narrower type and flag existing values that would fail.
- Values describe the product, not the pitch: "Cotton", not "Premium soft cotton".
- Put attributes that differ between variants (size, color) on the variant. Put shared attributes on the product.
- Report coverage for each required attribute and product type. Fill a gap from the supplier or the manufacturer, never by guessing.
