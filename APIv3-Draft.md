This page contains a draft of future versions of the [translationStudio API](https://door43.org/en/dev/api/translationstudio).

###These drafts are proposals and should not be relied upon in development.

> Values not currently defined are indicated by `[TBD]`

##Projects Catalog
`https://api.unfoldingword.org/ts/txt/3/catalog.json`
```
{
  "slug": "projects",
  "data":
[
  {
    date_modified: "20150826",
    lang_catalog: "https://api.unfoldingword.org/ts/txt/3/obs/catalog.json?date_modified=20150826",
    category_slugs: [ ],
    slug: "obs",
    sort: "01"
  },
  {
    date_modified: "20150827",
    lang_catalog: "https://api.unfoldingword.org/ts/txt/3/1ch/catalog.json?date_modified=20150827",
    category_slugs: [
      "bible-ot"
    ],
    slug: "1ch",
    sort: "13"
  },
  ...
]
}
```

##Source Languages Catalog
`https://api.unfoldingword.org/ts/txt/3/obs/catalog.json`
```
[
  {
    date_modified: "20141208",
    direction: "ltr",
    name: "English",
    slug: "en"
    project: {
      desc: "unfoldingWord | Open Bible Stories",
      category_names: [ ],
      name: "Open Bible Stories"
    },
    res_catalog: "https://api.unfoldingword.org/ts/txt/3/obs/en/catalog.json?date_modified=20141208"
  },
  ...
]
```

##Resources Catalog
`https://api.unfoldingword.org/ts/txt/3/obs/en/catalog.json`
```
[
  {
    
    date_modified: "20150826",
    name: "Open Bible Stories",
    slug: "obs",
    status: {
      checking_entity: "Distant Shores Media; Wycliffe Associates",
      checking_level: "3",
      comments: "Original source text.",
      contributors: "Distant Shores Media",
      publish_date: "2015-08-26",
      source_text: "en",
      source_text_version: "4",
      version: "4"
    },
    source_catalog: "https://api.unfoldingword.org/ts/txt/3/obs/en/obs/source/catalog.json?date_modified=20150826",
    tn_catalog: "https://api.unfoldingword.org/ts/txt/3/obs/en/obs/tn/catalog.json?date_modified=20150723",
    cq_catalog: "https://api.unfoldingword.org/ts/txt/3/obs/en/obs/cq/catalog.json?date_modified=20150506",
    tw_catalog: "https://api.unfoldingword.org/ts/txt/3/obs/en/obs/tw/catalog.json?date_modified=20150409"
  },
  ...
]
```

##translationNotes (tN)
Provides a frame level definition of translationNotes

`https://api.unfoldingword.org/ts/txt/3/obs/en/tn/catalog.json`
```
{
  chapters:[
    {
      slug:"01"
      frames:[
        {
          slug:"01",
          items:[
            {
              slug:"[TBD]",
              ref:"the forth day",
              text: "The next in the orderly series of days in which God created."
            },
            {
              slug:"[TBD]",
              ref:"God spoke",
              text: "God created the sun, moon, and stars by speaking a command."
            },
            ...
          ]
        },
        {
          slug:"02",
          items:[
             ...
          ]
        }
      ]
    },
    {
      slug:"02",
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

`https://api.unfoldingword.org/ts/txt/3/obs/en/cq/catalog.json`
```
{
  chapters: [
    {
      slug: "01"
      frames: [
        {
          slug: "01",
          items: [
            {
              slug:"[TBD]",
              q: "After the flood, did the people fill the earth as God had commanded?",
              a: "No. They gathered together and built a city.",
              ref: [
                "04-01",
                ...
              ]
            },
            {
              slug: "[TBD]",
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
          slug: "02",
          items: [
             ...
          ]
        }
      ]
    },
    {
      slug: "02",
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

`https://api.unfoldingword.org/ts/txt/3/obs/en/tw/catalog.json`
```
{
  chapters: [
    {
      slug: "01"
      frames: [
        {
          slug: "01",
          items: [
            {
              slug:"[TBD]"
            },
            ...
          ]
        },
        {
          slug: "02",
          items: [
             ...
          ]
        }
      ]
    },
    {
      slug: "02",
      frames: [
        ...
      ]
    },
    ...
  ]
}
```