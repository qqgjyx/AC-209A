# [MS4] Final Modeling + Deliverables [12/3 - 12/10]

Source: the course staff's Milestone 4 post on Ed, pasted by Juntang on 2026-12-04.

## Key dates

- Report, code and video link due: Thursday, December 10, 2026 at 9:59 pm ET. The Canvas assignment closes at 10:00 pm and late days cannot be used. An upload still in progress at 10:00 pm does not count, so start uploading early. If something goes wrong, submit what you have.
- Self and peer evaluation due: Friday, December 11, 2026 at 9:59 pm ET, on a separate Canvas assignment that opens after the Milestone 4 deadline. A student without a complete form gets an Incomplete on Milestone 4; this affects only that student.

Milestone 4 is 68% of the project grade: final report 35 points, video presentation 25 points, code 8 points. The self and peer evaluation is not graded but is required to pass.

One group member uploads the report and the code to the Milestone 4 assignment on Canvas and puts the video link in a comment on that submission. The submission counts for the whole group.

Citation policy: cite any use of generative AI and any outside resources in the report, video and code. A violation reduces the group's score, with no regrade.

## Final report (35 points)

A paper-style report on the final modeling work, written for a reader who has not seen the earlier milestones.

- Length: aim for 2000 to 2500 words. A few hundred words over costs nothing, but a 4000-word report loses points for writing. The count includes body text, figure and table captions, and footnotes. It excludes the title page, headings, references and the appendix.
- Format: a single PDF, for example `cs1090a_ms4_report_group<NN>.pdf`. The NeurIPS 2026 LaTeX template is recommended; any clean single-column format is fine. No two-column layouts, no screenshots of code, no figures whose text is too small to read.
- Appendix: optional, for extra figures, tables or method details. Graders are not required to read it.

The report must cover (section names are free):

1. Title, group Canvas number and group member names, on the first page.
2. Background and motivation: why the problem matters and who it affects.
3. Problem statement: the final question, the target, and the unit of observation.
4. Data and EDA: the data, and the EDA findings that shaped the modeling. Summarize; do not paste in the full Milestone 2 and 3 EDA.
5. Methods and models: the final pipeline, the models considered and why they were chosen, and training details such as data splits, tuning and hyperparameters.
6. Results and interpretation: quantitative results, a comparison with the Milestone 3 baseline, and what the model learned, for example from feature importance or error analysis.
7. Conclusions and discussion: what can and cannot be claimed, the limitations, and future work.
8. Broader impact: who benefits, what risks or harms deployment could bring, and how the work connects to wider questions in the field.
9. References: every outside source, including datasets, papers, code and generative-AI assistance.

AC209A groups: a group with one or more 209A students must use a method that was not covered in class, and must show that they understand it and why it suits the problem. This is assessed mainly in the Methods and Discussion sections of the report, with the video as supporting evidence. If unsure whether a method qualifies, ask the TF before submitting.

Grading: clarity and motivation; depth of the data and EDA work; justification of the modeling choices; results that are reported honestly, compared with the baseline, and interpreted; clear writing with readable, labeled and captioned figures; and complete citations.

## Video presentation (25 points)

A recorded talk of at most 6 minutes that takes the viewer from the motivation to the results.

- Graders stop watching at 6:00. Record at normal speed; a sped-up video counts as over the limit.
- Every group member appears on camera and presents a substantial part of the talk. For an accommodation, such as keeping the camera off, email the instructor and the TF before recording.
- Upload to YouTube as an unlisted video (preferred) or to Google Drive, and put the link in a comment on the Canvas submission. Anyone with the link must be able to watch it without signing in until January 31, 2027.

Cover, roughly in this order: introductions of the group members; background, motivation and problem statement; data and key EDA findings; modeling approach and training details; results and interpretation; conclusions and future work. The viewer can be referred to the report or the notebook for details.

Pavlos' presentation tips:

- Practice at least three times, and speak to the viewer instead of reading a script.
- Tell one connected story. Every slide should move it forward, and you should talk about every slide.
- Make one point per slide and keep the text short.
- Where you can, group ideas in threes, for example three takeaways or three reasons.
- Make plot text large enough to read without zooming, and label every axis (with units), title and legend.
- Use consistent font sizes, no more than three fonts, and highlight only key words.
- Check the audio, remove background noise, and make the transitions between slides smooth.
- Number your slides.
- Present as a team: introduce each other, say "we" instead of "I", and choose a suitable background on camera.
- Finish within the time limit and show your interest in the project.

Grading: technical content; story and organization; verbal clarity, including pace, intonation, audio quality and equal participation; slide quality; and staying within 6 minutes.

## Code (8 points)

One main notebook that runs the project from start to finish: it loads the data, trains the final models and produces the results in the report. Helper functions and side experiments can be in other `.py` or `.ipynb` files that the main notebook imports.

- Name it clearly, for example `cs1090a_ms4_main_group<NN>.ipynb`, with the group Canvas number and member names at the top.
- Use a markdown heading for each section, and explain the code in markdown cells between the code cells.
- List the dependencies in a `requirements.txt`, an `environment.yml` or a `%pip install --quiet` cell, and describe any other setup, such as a GPU. Use relative paths such as `./data/file.csv`.
- "Restart kernel and Run All" must finish without errors. If training takes hours, the notebook can load a saved model or intermediate file, as long as the code that created it is included. The notebook can use the internet.

How to submit the code: a single `.zip`, at most 50 MB, containing the main notebook and its supporting files. Leave out large datasets and say in the notebook how to get them. If the zip would be larger than 50 MB, upload a `.txt` file with a link to a specific commit in a public Git repository instead; the repository must stay public and unchanged until January 31, 2027.

Grading: organization and clarity; code quality (readable, commented, no dead code or leftover debugging cells); and reproducibility.

## Checklist

By Thursday, December 10 at 9:59 pm ET, one group member submits on the Milestone 4 assignment on Canvas:

1. The report as a PDF.
2. The code as a `.zip`, or a `.txt` file with a commit link.
3. The video link, in a comment on the submission.

By Friday, December 11 at 9:59 pm ET, each student submits the self and peer evaluation.

## Notes for this project

- The course overview page lists Milestone 3 as due Friday, December 4, while the Milestone 3 post says Saturday, December 5 at 9:59 pm ET. Check the due date Canvas shows.
- The project repository is private and holds no data, so the code goes in as a zip; the Drive pack (about 200 MB) stays outside it and the notebook says how to get it.
