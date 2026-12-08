# Future Presentations

Slide decks and learner handouts for the **NB News** web development course by Shaji Creative Labs, for the Coding for Future program: one deck and one handout for each of the six modules, for teaching in class and for self-study.

The course itself (lessons, class files, the NB News website and the Django project) lives in [ShajiHub/news-channel](https://github.com/ShajiHub/news-channel). See the live site at <https://shajihub.github.io/news-channel/>.

| Module | Slides | Handout |
|---|---|---|
| 1. HTML and CSS basics | [PowerPoint](slides/module-01-html-css-basics.pptx) | [Read](handouts/module-01-html-css-basics.md) · [PDF](handouts/module-01-html-css-basics.pdf) |
| 2. Layout, Bootstrap and multi-page sites | [PowerPoint](slides/module-02-layout-bootstrap-multipage.pptx) | [Read](handouts/module-02-layout-bootstrap-multipage.md) · [PDF](handouts/module-02-layout-bootstrap-multipage.pdf) |
| 3. Forms and JavaScript | [PowerPoint](slides/module-03-forms-javascript.pptx) | [Read](handouts/module-03-forms-javascript.md) · [PDF](handouts/module-03-forms-javascript.pdf) |
| 4. Python | [PowerPoint](slides/module-04-python.pptx) | [Read](handouts/module-04-python.md) · [PDF](handouts/module-04-python.pdf) |
| 5. SQL and databases | [PowerPoint](slides/module-05-sql-databases.pptx) | [Read](handouts/module-05-sql-databases.md) · [PDF](handouts/module-05-sql-databases.pdf) |
| 6. Django (or Flask) | [PowerPoint](slides/module-06-django.pptx) | [Read](handouts/module-06-django.md) · [PDF](handouts/module-06-django.pdf) |

**The decks** follow the lessons in [`curriculum/`](https://github.com/ShajiHub/news-channel/tree/main/curriculum): a title slide, the module roadmap, one divider per day or lesson, key ideas next to code from the class files, the NB News build step, practice, and a recap or checkpoint. Speaker notes are on many slides. They use the Shaji Creative Labs colours and logos, and open in PowerPoint, Keynote and Google Slides.

**The handouts** are for learners to read after class: key ideas with examples from the class files, common mistakes, exercises with answers, and a self-check list.

## Editing

The decks are built from [`source/content.js`](source/content.js) (all the slide text) by [`source/build_decks.js`](source/build_decks.js). To change a slide, edit `content.js` and rebuild:

```
cd source
npm install
npm run build
```

You can also edit a `.pptx` directly in PowerPoint; just remember that rebuilding overwrites it. The handout PDFs are made from the Markdown files with `python3 build_handouts.py <repository folder> assets` (needs Google Chrome and `pip install markdown`).

## Who made what

| Part | Made by |
|---|---|
| The NB News course: the modules, the order of the days, the project brief and the NB News website | **Shaji Creative Labs**, from teaching several cohorts. The lessons in [news-channel/curriculum](https://github.com/ShajiHub/news-channel/tree/main/curriculum) were organised from these class materials with help from Claude. |
| Code examples on the slides and in the handouts | **Shaji Creative Labs' class files** and the NB News site code in [news-channel](https://github.com/ShajiHub/news-channel) (each slide names the file it comes from). Some are shortened to fit a slide. |
| Slide text, speaker notes and slide design | **Claude** (an AI assistant from Anthropic), following the curriculum lessons |
| Handouts: explanations, common mistakes, exercises, answers and self-check lists | **Claude**. Some exercises reuse practice tasks from the curriculum and the Practice Test document. |
| Module 5, SQL and databases: its lessons, the practice database `nbnews.sql` and `try_sql.py` | **Claude**, new for this course and built on the NB News stories and contact form |
| Colours, logos and the Shaji Creative Labs name | **Shaji Creative Labs** brand |

Everything written by Claude was checked against the class files, and the SQL examples and Python script were run to test them. Review it as you would any teaching material before using it in class.
