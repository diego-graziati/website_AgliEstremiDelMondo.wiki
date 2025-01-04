# CONTENT JSON REFERENCE LIST

This page describes all jsons used in the content folder. These jsons are mainly used to display dynamic resources.

# Single-sessions jsons:
## Structure:
```
{
    "title": <title-name>,
    "date": <date>|"",
    "card-image": <card-image-path>|"",
    "sections":[{
       "name": <section-name>,
       "title": <section-title>,
       "image": <image-path>|"",
       "paragraphs": [<paragraph>,...]
    }, ...]
}
```
## Parameters description:
All parameters are required. In the case of lists, at least one member must be defined.
Some parameters allow the "" option: in this case, the website will use a default value.
### title:
Type: string.<br>
Allows deafult (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): yes.<br>
Description: this parameter will be the title displayed on the card and the actual page. It will search the translation code and, if none is found, it will use the actual text.<br>

### date:
Type: string.<br>
Allows deafult (""): yes.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter is considered only for sessions. It describes the date when the session has taken place.<br>

### card-image:
Type: string.<br>
Allows deafult (""): yes.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter specifies the path where the website can find the image to use as card background. If the default is used, it will use the specific default image.<br>

### sections:
Type: list of objects.<br>
Allows deafult (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: the sections are considered as reading blocks composed of an image and many paragraphs.<br>

## Example:
```json
{
    "title": "sessions.session_1.title",
    "date": "",
    "card-image": "",
    "sections":[{
       "name": "sessions_section_1",
       "title": "sessions.section_1.title"
       "image": "",
       "paragraphs": ["sessions.session_1.p1"]
    }]
}
```