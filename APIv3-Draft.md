This page contains a draft of future versions of the [translationStudio API](https://door43.org/en/dev/api/translationstudio).

###These drafts are proposals and should not be relied upon in development.

> Values not currently defined are indicated by `[TBD]`

##translationNotes (tN)
Provides a frame level definition of translationNotes

`https://api.unfoldingword.org/ts/txt/3/obs/en/tn.json`
```
{
  chapters:[
    {
      id:"01"
      frames:[
        {
          id:"01",
          items:[
            {
              id:"[TBD]",
              ref:"the forth day",
              text: "The next in the orderly series of days in which God created."
            },
            {
              id:"[TBD]",
              ref:"God spoke",
              text: "God created the sun, moon, and stars by speaking a command."
            },
            ...
          ]
        },
        {
          id:"02",
          items:[
             ...
          ]
        }
      ]
    },
    {
      id:"02",
      frames:[
        ...
      ]
    },
    ...
  ]
}
```

##checkingQuestions (cQ)
Profiles a frame level definition of checkingQuestions
> There can be some redundancy with checkingQuestions so we may separate it into two catalogs like we plan to with translationWords.

`https://api.unfoldingword.org/ts/txt/3/obs/en/cq.json`
```
{
  chapters: [
    {
      id: "01"
      frames: [
        {
          id: "01",
          items: [
            {
              id:"[TBD]",
              q: "After the flood, did the people fill the earth as God had commanded?",
              a: "No. They gathered together and built a city.",
              ref: [
                "04-01",
                ...
              ]
            },
            {
              id: "[TBD]",
              q: "How many different languages where there in the world at that time?",
              a: "There was only one language.",
              ref: [
                "04-01",
                ...
              ]
            },
            ...
          ]
        },
        {
          id: "02",
          items: [
             ...
          ]
        }
      ]
    },
    {
      id: "02",
      frames: [
        ...
      ]
    },
    ...
  ]
}
```

##translationWords (tW)
Provides a frame level definition of translationWords.
> Note: the actual definitions are supplied elsewhere due to common reuse of terms across projects. This eliminates redundant definitions.

`https://api.unfoldingword.org/ts/txt/3/obs/en/tw.json`
```
{
  chapters: [
    {
      id: "01"
      frames: [
        {
          id: "01",
          items: [
            {
              id:"[TBD]"
            },
            ...
          ]
        },
        {
          id: "02",
          items: [
             ...
          ]
        }
      ]
    },
    {
      id: "02",
      frames: [
        ...
      ]
    },
    ...
  ]
}
```