# [MS3] EDA, Initial Modeling, and Pipeline Development [11/16 - 12/5]

Source: the course staff's Milestone 3 post on Ed, copied 2026-12-04.

## Key dates

- Slides and notebook due: Saturday, December 5 at 9:59 pm ET (the submission window closes at 10:00 pm), or at the start of your presentation if it is earlier
- Presentation to your project TF: during the week of November 30 (Monday, November 30 to Sunday, December 6), at a time your group arranges with your TF
- Groups that present on Sunday, December 6 must still submit by Saturday, December 5 at 9:59 pm ET

Milestone 3 is worth 20% of the overall project grade. Late days cannot be used on project milestones.

## Objective

In Milestone 2 your group got the data, cleaned it and revised the project question. In this milestone your group explores the cleaned data, builds a first simple model, and plans how the rest of the project will train and evaluate models. The milestone has three parts.

1. Exploratory data analysis (EDA): study the cleaned data with plots and summary statistics. These must serve a clear purpose and be accompanied by interpretation. You may find the EDA results push you to further refine the project question, goals, and approach.
2. A baseline model: a first, simple model, or a small set of simple models. Every model your group builds later is compared against the baseline, so its purpose is to give a reference score to improve on. Its score does not need to be high, but this baseline should be more sophisticated then something like a the 'mean model.' You may want the performance of that model as well for comparison, but we are looking for application of course concepts and methods in your baseline. Often this baseline model is chosen to be an interpretable one to address your primary research question (thus will likely be a linear or logistic regression).
3. A clear description of the modeling pipeline: the sequence of steps from the cleaned data to the final evaluation. These steps are the preprocessing, the training of each model, and the evaluation of each model's predictions with metrics chosen for your project question.

## Deliverables

- An 8 to 10 minute presentation to your project TF, followed by about 10 minutes of questions and discussion. Plan for 25 minutes in total.
- The slides from your presentation, as a PDF.
- The Jupyter notebook (.ipynb) with your EDA, your baseline model and its results.

One member of the group uploads the slides and the notebook in a single submission to the Milestone 3 assignment on Canvas. The submission counts for everyone in your Canvas project group.

Grading focuses on the quality of your reasoning, not on the visual polish of the slides or on the score of the baseline model. Your answers to your TF's questions are also part of the grade.

## Presentation

- The presentation is on Zoom at a time arranged with your TF. It can be in person if everyone involved, including your TF, agrees.
- Every group member must be present, and each member should present for roughly the same amount of time.
- The presentation can be conversational. It does not need to be scripted.

A suggested structure:

1. A quick recap of Milestone 2: The project question, the data, and the preprocessing.
2. EDA: the main findings, and what they changed in your plan.
3. The baseline model: what it predicts, which features it uses, how your group trained and evaluated it, and its results.
4. The description of the modeling pipeline of your final models.
5. Next steps, including which group member does what, and any questions for your TF.

## Notebook

The notebook should begin with your Canvas project group number and the names of the group members. It should then show, in order:

1. Project question: the current project question. If the EDA led your group to change it, say how and why.
2. EDA: plots and summary statistics of the cleaned data. After each plot or table, add a short markdown cell that says what it shows and how it affects your plan. For example, a skewed feature that you will transform, a feature that you will drop, or an evaluation metric that you chose because one class is much smaller than the others.
3. Baseline model: which model your group chose and why, for example because it is simple, easy to interpret, and suited to the project question. State which data you used for training and which for validation, and if you did not use all of the rows, explain why. Describe the preprocessing, the parameter values you chose or tuned, and the metrics you used for evaluation.
4. Results: the performance of the baseline model on the validation data, measured with the metrics you chose. Say where the model does well and where it does poorly, and what your group plans to change in the next models.
5. The modeling pipeline: the steps from the cleaned data to the final evaluation, written as a diagram, a numbered list, or code. Include the assumptions you are making and the parameters you plan to tune.

Use a markdown heading for each of these parts, and start the notebook with a table of contents so that your TF can find each part. The notebook should run from top to bottom without errors. Add comments to code where its purpose is not clear from the code itself. There should not be any unused or commented out code in the notebook.

## Slide tips

- Make sure all slide content are earning their keep by contributing to explanation and communication
- Keep the text on each slide short; each slide should ideally contain one main point.
- Check that the text in every plot is large enough to read.
- Label the axes of every plot, and give each plot a title and, if needed, a legend.
- Number your slides, so that your TF can refer to a slide by its number during questions.
