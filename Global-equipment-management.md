# Equipment item data

# Data

## Required

- Image (one or more)
- Name
- Description
- Item type (tent, sleeping bag, etc.)
- Item group (core, sleeping, kitchen, clothing, etc.)
- Base data
    - Weight

## Item-specific data

Examples:

- Sleeping pads
    - R-value
    - Type (plain, self-insulated, insulated)
    - Width
    - Height
    - Folded volume
    - …
- Tents
    - Seasonality (summer, 3-seasons, 4-seasons, winter, etc.)
    - Persons count

## Item suggesting logic

1. Anyone can suggest an item
2. The moderator can edit and accept items. Or reject.

# Plan

1. Design database
2. Item suggestion form
3. Edit/moderation form
4. Equipment items list page
5. Equipment item page

# Schema

Schema provided by dbdiagram.io ([link](https://dbdiagram.io/d/[Perd]-Equipment-66eee06fa0828f8aa6992ab7))

<details>
<summary>
  Equipment schema
</summary>

<br>

![Perd  Equipment](https://github.com/user-attachments/assets/49528c2d-22cf-496f-b3f9-2d12b0fb743e)

```dbml
Table equipmentTypes {
  id integer [pk]
  name varchar [not null, note: "Tent, Sleeping bag, ..."]
}

Table equipmentGroups {
  id integer [pk]
  name varchar [not null, note: "Essential, Sleeping gear, ..."]
}

Table equipment {
  id integer [pk]
  name varchar [not null]
  description string
  weight integer [not null, default: 0]
  typeId integer
  groupId integer
  createdAt timestamp [not null, default: `now()`]
  updatedAt timestamp [not null, default: `now() on update`]

  indexes {
    typeId
    groupId
  }
}

Ref: equipment.typeId > equipmentTypes.id [delete: set null, update: cascade]
Ref: equipment.groupId > equipmentGroups.id [delete: set null, update: cascade]

enum attributeDataType {
  boolean
  string
  integer
  decimal
}

Table attributes {
  id integer [pk]
  name varchar [not null, note: "R-value, Width, Seasonality, ..."]
  dataType attributeDataType [not null, note: "Тип данных атрибута, например 'string', 'integer', 'decimal', 'boolean'"]
}

Table equipmentTypeAttributes {
  equipmentTypeId integer
  attributeId integer

  indexes {
    (equipmentTypeId, attributeId) [pk]
    equipmentTypeId
    attributeId
  }
}

Ref: equipmentTypeAttributes.equipmentTypeId > equipmentTypes.id [delete: cascade, update: cascade]
Ref: equipmentTypeAttributes.attributeId > attributes.id [delete: cascade, update: cascade]

Table attributeValues {
  id integer [pk]
  equipmentId integer
  attributeId integer
  value varchar [not null]

  indexes {
    (equipmentId, attributeId) [unique]
    equipmentId
    attributeId
  }
}

Ref: attributeValues.equipmentId > equipment.id [delete: cascade, update: cascade]
Ref: attributeValues.attributeId > attributes.id [delete: cascade, update: cascade]
```
</details>