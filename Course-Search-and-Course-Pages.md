# Course search and course pages

## Search

Search from the [home page](https://illini-scheduler.github.io/illini-scheduler/) or press `/` on any page. You can type:

- A course code in any spelling: `cs124`, `CS 124`
- A title or a nickname: `calc 2`
- A professor's name
- A **CRN**, which opens the course page on that exact section

Courses that run in summer or the coming winter session are marked. Summer and winter classes with no page here open Course Explorer instead. The home page also shows often-searched courses, the most-taken gen-ed courses and what just opened.

## Course pages

Each course page (for example [`/course/CS/124/`](https://illini-scheduler.github.io/illini-scheduler/course/CS/124/)) starts with one row per professor teaching the term:

- GPA in this course, and how far above or below the course average they grade
- Grade distribution
- Rate My Professors quality, difficulty and would-take-again, with rating counts
- Teaching awards: Teachers Ranked as Excellent, then the ISG FLEX Award
- Lectures taught and how many are open

Open a row to see that professor's sections, what students said about them in reviews posted on Illini Scheduler, their Rate My Professors reviews and tags, and exam notes. **Compare** shows a sortable table.

Below the professors:

- **Sections:** the CRN to copy, times, rooms, seat status, final exam, and links to live seats and Self-Service. Sections open from a dropdown.
- **When it's offered:** the offering pattern and a next-term prediction, and whether it runs in summer or winter session.
- **What changed** since earlier terms.

## Best pick score

Each professor gets one score for the course, from the course GPA, the professor's GPA difference, Rate My Professors and open seats. Small samples are pulled toward an average, every score has a breakdown, and you can change the weights. The formula is in [docs/DECISIONS.md](https://github.com/illini-scheduler/illini-scheduler/blob/main/docs/DECISIONS.md) D13.18.

## Seat status

Illini Scheduler knows whether a section is open, restricted or closed, but not how many seats are left: seat counts and waitlists exist only in Self-Service, which needs a NetID and is never read by the site.
