# Illinois Course Catalog

Course descriptions and General Education attributes for every course the University of Illinois Urbana-Champaign has listed in its class schedule, term by term, from Fall 2004 to the present. Everything is plain JSON.

The data comes from the university's public [Course Explorer API](https://courses.illinois.edu/cisdocs/). It is collected for [ratemytranscript.com](https://www.ratemytranscript.com), which scores the breadth of a transcript, and is published here so that others can study the curriculum without scraping it again.

This is not an official university publication. The university's Course Explorer is the authoritative source, and the course descriptions belong to the University of Illinois.

## Files

- `terms.json`: every term in the dataset, oldest first, with the path of its file, the number of courses, and the number carrying a General Education attribute.
- `courses/<year>/<term>.json`: every course listed that term, sorted by subject and number. `<term>` is `winter`, `spring`, `summer`, or `fall`.
- `gen-ed.json`: the General Education categories and the attribute codes within each.
- `prerequisite-kinds.json`: the kinds of prerequisite that are not a course, with a description of each. See [Prerequisites](#prerequisites).

Winter is the intersession that runs from December into January, and it belongs to the year it ends in: `courses/2027/winter.json` comes before `courses/2027/spring.json`. Winter terms begin in 2015.

## Course Records

Each term file is an array of records like this one:

```json
{
  "code": "CS 105",
  "subject": "CS",
  "number": "105",
  "title": "Intro Computing: Non-Tech",
  "description": "Computing as an essential tool of academic and professional activities. ...",
  "creditHours": "3 hours.",
  "courseSectionInformation": "Prerequisite: MATH 112.",
  "sectionDegreeAttributes": "Quantitative Reasoning I course.",
  "classScheduleInformation": "Students must register for one lab-discussion and one lecture section.",
  "genEd": ["1QR1"],
  "sectionTitles": [],
  "prerequisites": { "groups": [{ "courses": ["MATH 112"] }] }
}
```

| Field | Meaning |
|---|---|
| `code` | Subject and number, the usual way to name a course |
| `title` | The schedule's short title, often abbreviated |
| `description` | The catalog description as it read that term, or `null` |
| `creditHours` | Credit as the schedule words it, such as `"3 hours."` or `"1 TO 4 hours."` |
| `courseSectionInformation` | Notes about the course's sections, often prerequisites, or `null` |
| `sectionDegreeAttributes` | The schedule's sentence naming the course's General Education attributes, or `null` |
| `classScheduleInformation` | Registration notes, or `null` |
| `genEd` | General Education attribute codes, defined in `gen-ed.json`; empty for most courses |
| `sectionTitles` | Distinct titles of the course's sections that term. Special topics courses such as CS 498 name their topics here |
| `prerequisites` | The prerequisite statement parsed into courses and conditions, or `null` when the course states none. See [Prerequisites](#prerequisites) |

## Prerequisites

The catalog states prerequisites as prose: "Prerequisite: MATH 231 and PHYS 211; credit or concurrent registration in MATH 241, or consent of instructor." Each course record's `prerequisites` field turns that term's wording into a structure that can be checked and followed from course to course:

```json
{
  "code": "PHYS 212",
  "prerequisites": {
    "groups": [
      { "courses": ["PHYS 211"] },
      { "courses": ["MATH 241"], "concurrentOk": true }
    ]
  }
}
```

Every group must be met. A group is met by any one of its `courses`, or by any one of its `conditions`. So "ANTH 102 or consent of instructor" is one group with one course and one condition, and "Junior standing; consent of instructor" is two groups, each with no courses and one condition:

```json
{
  "groups": [
    { "courses": [], "conditions": [{ "kind": "standing", "text": "Junior standing", "levels": ["junior", "senior", "graduate"] }] },
    { "courses": [], "conditions": [{ "kind": "consent", "text": "consent of instructor", "from": "instructor" }] }
  ]
}
```

To keep the files small, fields that would be empty or false are left out.

| Field | Meaning |
|---|---|
| `groups[].courses` | Courses, any one of which meets the group. Always present; may be empty |
| `groups[].conditions` | Other ways to meet the group. Each has a `kind` from the table below and the catalog's `text`. Absent when there are none |
| `groups[].concurrentOk` | `true` when taking one of the courses in the same term is enough |
| `notes` | Things the statement says that are not requirements, each with a `kind` (`recommended`, `exclusion`, `reference`, or `other`), the `text`, and any `courses` it names |
| `uncertain` | `true` when the statement mixes "and" and "or" in a way that reads two ways, such as "A and B or C". It is recorded as A and (B or C) |

Conditions are sorted into these kinds, which `prerequisite-kinds.json` also lists:

| Kind | Meaning | Extra field |
|---|---|---|
| `standing` | Class standing | `levels`: the standings that qualify, from `freshman`, `sophomore`, `junior`, `senior`, `graduate`. "Junior standing" is read as junior or beyond |
| `consent` | Approval from a person or office | `from`: `instructor`, `department`, `advisor`, or `program` |
| `program` | Being in a particular major, minor, program, college, or curriculum | `levels` when a standing is also named, as in "graduate standing in Music" |
| `audition` | An audition, portfolio review, interview, or application | |
| `placement` | A placement or proficiency exam, or a test score | |
| `gpa` | A minimum grade point average | `minimum` when stated |
| `composition` | Completion of the campus Composition I requirement | |
| `coursework` | Coursework described without naming a course, such as "one year of college literature" | |
| `experience` | Experience, knowledge, or skill gained outside a named course | |
| `equivalent` | An unnamed equivalent of the listed courses | |
| `other` | Not classified; read the `text` | |

Things to know about this field:

- It is produced by rules, not by hand, and the catalog's prose is irregular. The wording it was read from is in the same record, in `description` or `courseSectionInformation`, from "Prerequisite" on. Check it before relying on a record, and treat `uncertain` records with care.
- A course named in `courses` is one the catalog has listed in some term. It may no longer be offered.
- A cross-listed course whose description only says "See" another course has `null`. Use the course it points to.
- Because each term is parsed separately, comparing a course across terms shows how its prerequisites changed.

## What to Know Before Using It

- A record describes a course in one term. The same course appears once in every term it was listed, and its title, description, and attributes can change between terms. That is what makes the history useful.
- A course is included when the schedule listed it, whether or not it ran or anyone enrolled.
- `genEd` records the attributes a course carried in that term. Courses gain and lose them over time.
- A cross-listed course appears under each of its subjects. The description usually begins "Same as" and names the others.
- Sections, meeting times, rooms, enrollment, and instructors are not included.
- Recent terms are scraped again while registration is open, so the newest files can change. Older terms are fixed.

## Updates

Each term is added once the university publishes its schedule. The files are generated, so please don't send pull requests that edit them; open an issue if something looks wrong.
