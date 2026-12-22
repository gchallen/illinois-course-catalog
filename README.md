# Illinois Course Catalog

Course descriptions and General Education attributes for every course the University of Illinois Urbana-Champaign has listed in its class schedule, term by term, from Fall 2004 to the present. Everything is plain JSON.

The data comes from the university's public [Course Explorer API](https://courses.illinois.edu/cisdocs/). It is collected for [ratemytranscript.com](https://www.ratemytranscript.com), which scores the breadth of a transcript, and is published here so that others can study the curriculum without scraping it again.

This is not an official university publication. The university's Course Explorer is the authoritative source, and the course descriptions belong to the University of Illinois.

## Files

- `terms.json`: every term in the dataset, oldest first, with the path of its file, the number of courses, and the number carrying a General Education attribute.
- `courses/<year>/<term>.json`: every course listed that term, sorted by subject and number. `<term>` is `winter`, `spring`, `summer`, or `fall`.
- `gen-ed.json`: the General Education categories and the attribute codes within each.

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
  "sectionTitles": []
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

## What to Know Before Using It

- A record describes a course in one term. The same course appears once in every term it was listed, and its title, description, and attributes can change between terms. That is what makes the history useful.
- A course is included when the schedule listed it, whether or not it ran or anyone enrolled.
- `genEd` records the attributes a course carried in that term. Courses gain and lose them over time.
- A cross-listed course appears under each of its subjects. The description usually begins "Same as" and names the others.
- Sections, meeting times, rooms, enrollment, and instructors are not included.
- Recent terms are scraped again while registration is open, so the newest files can change. Older terms are fixed.

## Updates

Each term is added once the university publishes its schedule. The files are generated, so please don't send pull requests that edit them; open an issue if something looks wrong.
