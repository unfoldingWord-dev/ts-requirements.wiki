This page contains a draft of future versions of the [translationStudio API](https://door43.org/en/dev/api/translationstudio).

> These drafts are proposals and should not be relied upon in development.

##translationNotes (tN)
`https://api.unfoldingword.org/ts/txt/3/obs/en/tn.json?date_modified=20150723`
```
{
  chapters:[
    {
      id:"01"
      frames:[
        {
          id:"01",
          tn:[
            {
              id:"",
              ref:"the forth day".,
              text: "The next in the orderly series of days in which God created.",
            },
            {
              id:"",
              ref:"God spoke",
              text: "God created the sun, moon, and stars by speaking a command."
            }
          ]
        },
        {
          id:"02",
          notes:[]
        }
      ]
    },
    {
      id:"02",
      frames:[]
    },
    ...
  ]
}

```