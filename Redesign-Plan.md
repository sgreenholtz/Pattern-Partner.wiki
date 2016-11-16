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

| User | Key |
|---|---|
| UserID  | PK  |
| PatternID  | FK  |
| ActiveRow  |   |
| Repeat |   |

### Features
#### Images
* pull all images from file/website
* allow user to pick 1 image for the top and # images to put throughout
* link images in the body to a specific line

#### Web Scraping
* use JSoup to scrape all the data from a website

#### Click and Drag
* using [JQuery-UI](https://jqueryui.com/selectable/), allow users to click and drag to select lines

#### JSON Data
* replace current client side code with JSON processing
* connect server and client with JSON
* Spring Boot?

#### Text Edit Embedded
* embed a text editor inside the site rather than having to download and re-upload reformatted text