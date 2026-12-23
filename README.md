# Reditus Faith

`index.html` is Reditus Faith: a Catholic study companion built on the Reditus brand (emblem, wordmark and the Reditus font in `fonts/`), and a sibling of Reditus Fitness.

Live version: https://claude.ai/artifact/YFpeHrkaDWjfrTP3dLxPvd

### Features

- **Today.** The day's place in the liturgical year, its season and week, its liturgical colour (which tints the page), the saints of the day with short bios, a daily excerpt from the Church Fathers, and the feasts coming up.
- **Calendar.** A month view of the General Roman Calendar as observed in the United States, with each day marked in its colour. Easter, Advent, Lent, Ordinary Time weeks and the moveable feasts are computed for any year.
- **Saints.** About 140 holy men and women: the saints of the calendar, the saints canonized in 2025, and Americans whose causes are open (Blessed, Venerable and Servant of God). Each has an original emblem drawn from their traditional symbols in the Reditus style (red inner ring for martyrs, broken ring for open causes), feast day, dates, patronages and a short life. Filter by group, or tap a patronage to find a patron saint.
- **Suggest a saint.** In the Saints tab, people the app is shared with as Contributors can suggest a missing saint. Claude checks each suggestion with a web search of Church sources and shows its verdict and sources. The owner reviews, edits and approves suggestions in the same tab, and approved saints appear for everyone. This uses the Claude artifact database and only works inside Claude.
- **Bible.** The complete Douay-Rheims Bible (Challoner revision), all 73 books with Challoner's chapter summaries and footnotes, all public domain. Go to a passage with Douay-Rheims or modern names (`Rom 6:4`, `1 Sam 3`, `Rev 21`), search words across every verse, and pick up where you left off. The text is in `bible.json`, one chapter per line, built from SupernerdMedia/DouayRheimsBible (MIT).
- **Bible in a Year.** Inside the Bible tab: a 365-day plan with three daily readings (Old Testament, Psalms and Wisdom, New Testament) that covers all 73 books, about 100 verses a day. Pick a start date, mark days read, and tap any reading to open it. In Claude, progress is saved privately to each person's account; elsewhere it stays on the device.
- **Church Fathers.** Writers from the Didache to Vincent of Lérins, filterable by topic (baptism, Eucharist, Trinity, Church and bishops, Scripture and Tradition, martyrdom). Short excerpts come from public-domain translations; full texts link to New Advent.
- **Catechism in a Year.** Inside the Catechism tab: all 2,865 paragraphs in 365 days, about eight a day, with the Part and topic for each day. Each day links to the official text online. Progress saves like Bible in a Year.
- **Roman Catechism.** The complete Catechism of the Council of Trent (1566) to read in the app, by Part and section. Each day of Catechism in a Year also includes a matching Roman Catechism reading in the app, since both catechisms follow the same four parts. Text in `roman-catechism.json`.
- **Catechism lookup.** Search topics by name or jump to any paragraph (1 to 2865). The Catechism is copyrighted, so links open the text online rather than copying it in.

The calendar is simplified, so rare transfers may differ from the official ordo.

### Credits

- Bible text: the Douay-Rheims Bible, Challoner revision (public domain), with Challoner's summaries and notes, from [SupernerdMedia/DouayRheimsBible](https://github.com/SupernerdMedia/DouayRheimsBible) (MIT License).
- Roman Catechism: the 1923 McHugh and Callan translation (public domain in the U.S.), from [mborders/romanus](https://github.com/mborders/romanus) (MIT License).
- Church Fathers excerpts: public-domain translations; full texts link to New Advent.
- Catechism links open the official text online; it is not copied into the app.
- Saint emblems are original drawings.
