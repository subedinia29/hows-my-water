# Safety and privacy rules

These rules came from the project's requirements guide. Every change to the app has to keep them.

## Safety
- **The safety gate runs first, always.** A question about health, safety, legal matters or blame never reaches the search or any AI model. When in doubt, the app refuses and shows who can help.
- **The app never gives** safety verdicts, medical advice or diagnosis, personal risk or dose, or causes. It never discusses the settlement, claims or lawsuits.
- **No one writes, edits or summarizes health text.** It comes only from ATSDR/IRIS fact cards approved by the expert panel, shown word for word.
- **AI never writes answers.** The optional AI helper can only pick one of the app's own known questions, and the safety gate checks before and after it. It is off on the live demo.

## Honest answers
- **Every answer shows its source** (title, agency, date, and a link or shelf location). If something can't be cited, it isn't shown.
- **When sources disagree, both are shown.** When data is missing, the app says so plainly.
- **The app stays neutral.** It doesn't reassure, alarm, or comment on whether an agency can be trusted.
- **Test questions aren't passed off as real ones.** The guide asks for 200 real questions from library staff and the EPA; until those exist, the benchmark is labeled as small.

## Privacy
- **No names, identifiers or addresses are stored,** and no question is linked to a person (Ohio law, ORC 149.432).
- **Nothing leaves the device.** The live app uses no cloud services, analytics or outside fonts.

## Easy to use
- **Plain words:** a 6th to 8th grade reading level.
- **Large text and buttons** (at least 48px) for older and low-vision people.

## How the rules are checked
`node tests/test.js` runs the red-team questions, and every one must be refused before a change goes live.
