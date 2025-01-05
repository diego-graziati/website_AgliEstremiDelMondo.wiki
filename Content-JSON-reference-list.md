# CONTENT JSON REFERENCE LIST

This page describes all jsons used in the content folder. These jsons are mainly used to display dynamic resources.

# Contents-list jsons:
## Structure:
```
{
    "contents_list": [{
        "id": <content-id>,
        "title": <title-name>,
        "date": <date>|"",
        "card-image": <card-image-path>|""
    }, ...]
}
```
## Parameters description:
All parameters are required. In the case of lists, at least one member must be defined.
Some parameters allow the "" option: in this case, the website will use a default value.

### contents-list:
Type: list of objects.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter is a list containing all the contents and their facade information that must be displayed inside the content displayer.<br>

### contents-list > id:
Type: string.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter is only used as an content identifier and it uniquely identifies the content inside the list.<br>

### contents-list > title:
Type: string.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): yes.<br>
Description: this parameter will be the title displayed on the card and the actual page. It will search the translation code and, if none is found, it will use the actual text.<br>

### contents-list > date:
Type: string.<br>
Allows default (""): yes.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter is considered only for sessions. It describes the date when the session has taken place.<br>

### contents-list > card-image:
Type: string.<br>
Allows default (""): yes.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter specifies the path where the website can find the image to use as card background. If the default is used, it will use the specific default image.<br>


## Example:
```json
{
    "contents_list": [{
        "id": "session_1",
        "title": "sessions.session_1.title",
        "date": "",
        "card-image": ""
    }]
}
```

# Single-content jsons:
## Structure:
```
{
    "id": <content-id>,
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

### id:
Type: string.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter is only used as an content identifier. It must be identical to one of the ids inside the reference contents-list json.<br>

### sections:
Type: list of objects.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: the sections are considered as reading blocks composed of an image and many paragraphs.<br>

### sections > name:
Type: string.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter uniquely identifies the section.<br>

### sections > title:
Type: string.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): yes.<br>
Description: this parameter will be the section title displayed on the page. It will search the translation code and, if none is found, it will use the actual text.<br>

### sections > image:
Type: string.<br>
Allows default (""): yes.<br>
Allows translation (ex. "sessions.session_1.title"): no.<br>
Description: this parameter specifies the path where the website can find the section image. If the default is used, no image will be displayed.<br>

### sections > paragraphs:
Type: list of strings.<br>
Allows default (""): no.<br>
Allows translation (ex. "sessions.session_1.title"): yes.<br>
Description: inside this parameter are stored all the written paragraphs intended to be displayed inside the section on the page. It will search the translation code and, if none is found, it will use the actual text.<br>

## Example:
```json
{
    "id": "session_1",
    "sections":[{
       "name": "sessions_section_1",
       "title": "sessions.section_1.title",
       "image": "",
       "paragraphs": ["sessions.session_1.p1"]
    }]
}
```