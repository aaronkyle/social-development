# Survey, respondent and record identification

The identification fields define the identifiers and interview details needed to connect a questionnaire to its respondent, enumerators and location. Protect direct identifiers separately from analytical releases and use persistent record keys for linkage.

Project questionnaire · [Indonesia/Maluku](./baseline-survey-indonesia.md) · [Survey design](./questionnaire-and-fieldwork.md)


## Design use

Use separate keys for interview, household, person, structure and geographic location. Preserve a record of replacements and corrections rather than reusing identifiers, and specify which roles can access names, contact details and precise coordinates.

## Instrument review

Some Indonesian terms appear in the source response column rather than its translation column, including “bnetuk”. Their recorded placement is preserved for language review.

## Surveyor identity

<div role="region">
<table>
<caption>English and Bahasa Indonesia follow the recorded language columns. Scroll horizontally on smaller screens.</caption>
<colgroup><col><col><col></colgroup>
<thead><tr><th scope="col">Item</th><th scope="col">Question / field</th><th scope="col">Response options and notes</th></tr></thead><tbody>
<tr><th scope="row">1</th><td><div>form number</div></td><td><div>bnetuk</div></td></tr>
<tr><th scope="row">2</th><td><div>surveyor ID</div></td><td><div>surveyor ID</div></td></tr>
<tr><th scope="row">3</th><td><div>surveyor 2 ID</div></td><td><div>surveyor 2 ID</div></td></tr>
<tr><th scope="row">4</th><td><div>camera ID</div></td><td><div>ID kamera</div></td></tr>
<tr><th scope="row">5</th><td><div>GPS ID</div></td><td><div>ID GPS</div></td></tr>
<tr><th scope="row">6</th><td><div>village, subdistrict/district</div></td><td></td></tr>
<tr><th scope="row">7</th><td><div>interview date</div></td><td><div>(mm/dd/yyyy)</div></td></tr>
<tr><th scope="row">8</th><td><div>duration</div></td><td><div>(hh:mm)</div></td></tr>
<tr><th scope="row">9</th><td><div>notes</div></td><td></td></tr>
</tbody></table>
</div>

## Respondent identity

<div role="region">
<table>
<caption>English and Bahasa Indonesia follow the recorded language columns. Scroll horizontally on smaller screens.</caption>
<colgroup><col><col><col></colgroup>
<thead><tr><th scope="col">Item</th><th scope="col">Question / field</th><th scope="col">Response options and notes</th></tr></thead><tbody>
<tr><th scope="row">10</th><td><div>name of respondent</div><div lang="id"><span>Bahasa Indonesia</span>nama</div></td><td><div>(first, middle, last name)</div></td></tr>
<tr><th scope="row">11</th><td><div>available ID</div></td><td><ul><li><div>national ID</div><div><strong>Note:</strong> (only one; in order of preference)</div></li><li><div>postal ID</div></li><li><div>voter’s ID</div></li><li><div>driver’s license</div></li><li><div>birth certificate</div></li><li><div>marriage certificate</div></li><li><div>others, specify</div></li></ul></td></tr>
<tr><th scope="row">12</th><td><div>photo ID</div></td><td><ul><li><div>(file ID)</div><div><strong>Note:</strong> Note 2: Respondent must be a member of the household. Details must be recorded in the Table on pages 4</div></li><li><div>incl. camera no</div><div><strong>Note:</strong> /* This is another point that could be programatically tied together */</div></li><li><div>incl. photo number</div><div><strong>Note:</strong> /* To keep track of the relationship of images to specific response questions, such a identifying a person, we could integrate a "capture" feature within specific sections for data collection. */</div></li></ul></td></tr>
<tr><th scope="row">13</th><td><div>sex</div><div lang="id"><span>Bahasa Indonesia</span>jenis kelamin</div></td><td><ul><li><div>male</div><div><strong>Note:</strong> * Must be recorded. Give an approximation if the actual date is unknown. **</div></li><li><div>female</div></li></ul></td></tr>
<tr><th scope="row">14</th><td><div>age</div><div lang="id"><span>Bahasa Indonesia</span>umur</div></td><td><div>(note years of age; estimate if unknown)</div><div><strong>Note:</strong> * Must be recorded. Give an approximation if the actual date is unknown. **</div></td></tr>
<tr><th scope="row">15</th><td><div>date of birth</div></td><td><div>(mm/dd/yy)</div><div><strong>Note:</strong> * Must be recorded. Give an approximation if the actual date is unknown. **</div></td></tr>
<tr><th scope="row">16</th><td><div>father’s name</div></td><td><div>(first, middle, last name)</div></td></tr>
<tr><th scope="row">17</th><td><div>mother’s name</div></td><td><div>(first, middle, last name)</div></td></tr>
<tr><th scope="row">18</th><td><div>civil status</div></td><td><ul><li><div>belum menikah</div></li><li><div>single</div></li><li><div>married</div></li><li><div>widowed</div></li></ul></td></tr>
<tr><th scope="row">19</th><td><div>birthplace</div></td><td></td></tr>
<tr><th scope="row">20</th><td><div>inhabitant of this village since year…</div></td><td><div>migrant from ...</div></td></tr>
<tr><th scope="row">21</th><td><div>residency status</div></td><td><ul><li><div>resident</div></li><li><div>normally resident (absent)</div></li><li><div>temporary resident</div></li><li><div>non-resident (outside project-affected villages)</div></li></ul></td></tr>
</tbody></table>
</div>

## Source

[Questionnaire working file](https://github.com/aaronkyle/social-development/blob/6874ccb1ddd81ae5777934682c99624ea8713616/thematic-issues/social-impact-assessment/baseline-surveys/survey-form_structured-ID.md) in the versioned project survey collection.
