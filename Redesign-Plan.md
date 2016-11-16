### Data Design

#### Pattern Document
Document-style storage helps with easy save and retrieval. This data remains static, so it is well suited for a document type storage
```
{
id:
title:
images: [ {
             path:
             rowId:
          }, {...}
        ]
materials: ["100 yrds...", "..."]
instructions: ["row 1...", "row 2..."]
}
```

#### User Table
Information about where the user is in the pattern works well as a table, because the data changes frequently

|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |