******This page is under construction******

# Big Picture

https://docs.google.com/document/d/139IdvveCE2-zjal9smsJAt4GUA1HhavFfZRJ32u5IE4/edit

# API

## Endpoint

`http://td.unfoldingword.org/api/new-language-questions/` returns ...

## Data
```
{
    "meta": {
        "order": [
           { "questions": [1, 2, 4, 3] },
           { "questions: [5, 10, 12, 8] },
           ...
        ]
    },
    "data": [
        {
            "id": 1,
            "question": "What do you call your language?",
            "helpText": "",
            "input": "str",
            "required": true,
            "query": ""
        },
        ...
    ]
```

## Field Description

- `meta` - non-data info
   - `order` - sorted list of question groups
      - `questions` - sorted list of questions `id`
- `data` - collection of questions to be displayed
   - `id` - DB primary key according to translationDatabase
   - `question` - Question string
   - `helpText` - Info that may be helpful to user (optional)
   - `input` - Type of user input interface
   - `required` - Indicate whether user can skip this question
   - `query` - DB command to execute based on user's answer (optional)