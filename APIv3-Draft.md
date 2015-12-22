> UPDATE: we are developing an alternate version of this api at http://www.jsoneditoronline.org/?id=b6377dd0ce7f9a0fd7cffd1babb7deab

This page contains a draft of future versions of the [translationStudio API](https://door43.org/en/dev/api/translationstudio).

> NOTE: we will likely migrate to the structure used by the unfoldingWord app.

###These drafts are proposals and should not be relied upon in development.

> Values not currently defined are indicated by `[TBD]`

##Projects Catalog
`https://api.unfoldingword.org/ts/txt/3/catalog.json`
```
[
  {
    mod: "20150826",
    lang_cat: "https://api.unfoldingword.org/ts/txt/3/obs/catalog.json?mod=20150826",
    category_slugs: [ ],
    slug: "obs",
    sort: "01"
  },
  {
    mod: "20150827",
    lang_cat: "https://api.unfoldingword.org/ts/txt/3/1ch/catalog.json?mod=20150827",
    category_slugs: [
      "bible-ot"
    ],
    slug: "1ch",
    sort: "13"
  },
  ...
]
```

##Source Languages Catalog
`https://api.unfoldingword.org/ts/txt/3/obs/catalog.json`
```
[
  {
    mod: "20141208",
    dir: "ltr",
    name: "English",
    slug: "en"
    proj: {
      desc: "unfoldingWord | Open Bible Stories",
      category_names: [ ],
      name: "Open Bible Stories"
    },
    res_cat: "https://api.unfoldingword.org/ts/txt/3/obs/en/catalog.json?mod=20141208"
  },
  ...
]
```

##Resources Catalog
`https://api.unfoldingword.org/ts/txt/3/obs/en/catalog.json`
```
[
  {
    
    mod: "20150826",
    name: "Open Bible Stories",
    slug: "obs",
    status: {
      checking_ent: "Distant Shores Media; Wycliffe Associates",
      checking_lvl: "3",
      comments: "Original source text.",
      contributors: "Distant Shores Media",
      pub_date: "2015-08-26",
      src_text: "en",
      src_ver: "4",
      ver: "4"
    },
    src_cat: "https://api.unfoldingword.org/ts/txt/3/obs/en/src/catalog.json?mod=20150826",
    tn_cat: "https://api.unfoldingword.org/ts/txt/3/obs/en/tn/catalog.json?mod=20150723",
    cq_cat: "https://api.unfoldingword.org/ts/txt/3/obs/en/cq/catalog.json?mod=20150506",
    tw_cat: "https://api.unfoldingword.org/ts/txt/3/obs/en/tw/catalog.json?mod=20150409",
    twa_cat: "https://api.unfoldingword.org/ts/txt/3/obs/en/twa/catalog.json?mod=20150409"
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

##Translation Academy (tA)
First we have a list of all the articles
```
{
  "volumes": [
    {
      "id": "vol1",
      "title": "Vol 1",
      "manuals": [
        {
          "id": "translate",
          "title": "Translation Manual",
          "articles": [
            {
              "id": "translate_unknowns",
              "title": "Translate Unknowns",
              "text": "<h2 class=\"sectionedit1\" id=\"translate-unknowns\">\n Translate Unknowns..."
            },
            ...
          ]
        },
        ...
      ]
    },
    ...
  ]
}
```

Then we have a menu hierarchy
```
todo
```