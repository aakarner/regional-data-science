---
layout: page
title: Syllabus
description: >-
    Course policies and information.
---

# Syllabus
{:.no_toc}

**CRP 384 · Regional Data Science for Mobility Justice**<br>
The University of Texas at Austin, Spring 2027

This class will meet in person on Thursdays from 2 to 5 p.m. in Sutton Hall 3.126.
{: #teaching-modality }

**Instructor** — Alex Karner. The best way to reach me is by direct message (DM) on Microsoft Teams. You can also email me at [alex.karner@utexas.edu](mailto:alex.karner@utexas.edu).

**Office hours** — Wednesdays from 1 to 3 p.m. or by appointment. [Schedule a meeting](https://calendar.google.com/appointments/schedules/AcZssZ3AKeJnQLNZ5Lj2Twn5C_Fd77sJfrjQceeRNheMlG0vFQ1CkID9lgB9P5lYwRjHwYukt9FL1eP-).

**Prerequisites** — Enrollment requires graduate standing and the consent of your graduate adviser. No prior programming experience is required.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Overview

Transportation equity means different things to different people. Over the past 10 years, academic and applied research on the topic has exploded. New terms like transport justice and mobility justice have emerged with different diagnoses of the problem and recommendations for solutions. At their core, these different perspectives all desire similar outcomes—fair transportation systems that connect people to the opportunities they need to lead a meaningful life. But their emphases on process versus outcomes, historical injustice versus future-oriented planning, and the scale of analysis all differ substantially.

I've been working in the areas of transportation equity and justice analysis for over 10 years and I have the overwhelming sense that our methods have stagnated. We have access to some pretty sophisticated data and methods. But academics and practitioners generally don't use advances in theory to inform their analyses. In this course, we'll try to do something about that.

In the spring of 2022, I asked the students in this class to apply some of these ideas to Project Connect, Austin's long-range plan for expanding public transit. *How can we work to ensure a just Project Connect?*

The [*ATX Transit Report*](https://www.dropbox.com/scl/fi/klm520aoqnulc3j35rw17/ATX-Transit-Report-FINAL.pdf?rlkey=3pvpxpwcumpdkb292syortb2j&dl=0#page=16) we wrote that semester tells the story of two riders at North Lamar Transit Center. They'd planned to pick up groceries before a night shift. They waited over an hour to find out their bus wasn't coming. Suppose we used the published schedule to calculate how many jobs they could get to in 45 minutes. What, if anything, would we have learned about the problem they were having?

Five years later, I'd like us to go back and see what became of the ten recommendations we made in that report. Are riders' needs and agency practices better aligned than they were in 2022 or are they further apart? And what, if anything, did we get wrong the first time around?

We'll settle on a question as a class, do some analysis of our own in R, and write a [joint report](#final-project). When we're done, I'd like you to be able to point to a passage in one of the [four books](#required-links) we read and show me how it changed what you measured, how you measured it, or what you made of the results.

The course will operate as an applied research seminar, blending in-class discussion, written reflections, policy analysis, GIS lab work, and guest speakers. I do not plan to offer traditional lectures very much, although I will elaborate on key concepts during our discussion time.

Plan on spending **6–8 hours a week outside of class** on this course. For the first few weeks, most of that time will go to reading and preparing for our discussions. As the semester progresses, we'll do less reading and you'll spend more of that time reviewing the decisions local agencies have made since 2022, writing and debugging code, and putting together our report.

# Learning objectives

Through in-class writing and discussion, applied data science exercises, and a final project, you'll learn to connect ideas about transportation justice to the choices you make as an analyst.

Specifically, the course has several broad categories of learning objectives. These include those related to defining, applying, and critically engaging with key equity and justice theories and concepts as well as others that are focused more on geographic information systems (GIS) and GIScience data and methods. 

## Transportation equity, transportation justice, and mobility justice
We will engage with the emerging literature on mobility justice and place it within the context of earlier work on transportation equity and justice. Specifically, we will:

- Articulate and compare key contemporary ideas about transportation justice and equity
- Problematize standard engineering approaches to transportation planning and transportation equity
- Describe how public transit (and transportation in general) is political
- Motivate public engagement work in notions of dignity and repair
- Compare and contrast different methods for achieving equity and justice

## GIS/GIScience

In addition to covering the transportation and mobility justice literature, we will learn contemporary analytical methods for evaluating integrated transportation and land use systems using the programming language R. We'll use RStudio to write, run, and debug our code. Specifically, we will:

1. apply GIScience methods and data to address accessibility and equity challenges,
2. use specific pieces of software, tools, and data and 
3. apply general programming and GIS best practices. 

Some of these objectives you may already be familiar with while others might be completely new. Even if we do not cover a specific problem type during the class, once it is over, you should be familiar with the types of problems that GIScience methods can solve and the data available to solve them. You will be able to interrogate the implications of specific analytical choices (e.g., areal units, data sources, metrics) to determine the best approach for a given situation.

Specific learning objectives within each of the three categories are as follows:

### Accessibility and equity

Accessibility—defined simply as ease with which people can reach valued opportunities—is the fundamental benefit conferred by a transportation system. Accessibility undergirds travel behavior and land use. Students will calculate, compare, and critically evaluate different measures of multimodal accessibility in a GIS-T environment.

Social equity, fairness, and justice are transportation planning goals embedded in federal law and guidance but whose analysis is often poor or nonexistent. Additionally, evidence is mounting that more equitable cities and regions are also more economically competitive and environmentally sustainable. Students will use results drawn from their GIS-T investigations to operationalize and assess equity conditions in cities and regions across the United States.

### Specific software, tools, and data

Students will gain proficiency in contemporary software, tools, and data to assess accessibility and equity in transportation systems including:

* R and RStudio to calculate service areas, travel times, and routes and conduct equity analysis.
* R packages including `dplyr` for data wrangling, `sf` for spatial analysis, and `ggplot2` for maps and figures.
* OpenStreetMap as a source of free, readily accessible data with which to build routable networks.
* General Transit Feed Specification (GTFS) data to represent transit networks and travel times by public transit within a GIS-T framework.
* The US Census Bureau and the R package `tidycensus` as valuable sources of demographic, employment, and transportation information.
* Other software, tools, and data according to student interest.
* General programming and GIS best practices.

Students will also gain invaluable experience with data management and programming including:

- Troubleshooting and resolving challenging problems that arise when using a particular piece of software or developing your own scripts.
- Writing elegant and well-commented scripts and code.
- Acquiring, organizing, and managing large amounts of data and complex analyses.

# Course expectations and policies

## Texas Senate Bill 17

[Texas Senate Bill 17](https://capitol.texas.gov/tlodocs/88R/billtext/pdf/SB00017F.pdf#page=3) specifically exempts academic course instruction from the restrictions in Section 51.3525(b)(1). In our class, students should not feel the need to censor their speech pertaining to topics including, but not limited to, race and racism, structural inequality, LGBTQIA+ issues, or diversity, equity, and inclusion.

## Class attendance
{: #attendance }

I expect you to attend all class sessions, and I'll take attendance each week. If you need to miss a class or know you're going to be late, you must **check in with me beforehand**. A DM on Teams is best, but email is fine too. If an emergency prevents you from doing so, please get in touch as soon as you can.

I consider your attendance when assigning your [participation grade](#participation), which counts for 20% of your course grade. Once I've calculated your letter grade, I apply the School of Architecture's separate penalty for unexcused absences.

<u>Punctual and regular attendance is mandatory.</u> Participation within the course is expected. With three (3) unexcused absences, your final grade for the course will be lowered by a full letter grade. The final grade will be lowered by a full letter grade for each unexcused absence thereafter. Aside from religious observances, absences are only excused with written documentation of a medical issue or family emergency. You are responsible for completing work missed due to excused absences and initiating communication with the instructor to determine due dates.
{: #class-attendance }

If a student is late (5 minutes after the start of class) three (3) times, it will be counted as one (1) unexcused absence. Students should notify the instructor prior to class if lateness or absence is known in advance. Students must notify instructors directly regarding lateness or absences; Asking a classmate to inform the instructor is not acceptable.

### Religious holy days

By [UT Austin policy](https://catalog.utexas.edu/general-information/academic-policies-and-procedures/attendance/), you must notify me of your pending absence for a religious holy day as far in advance as possible of the date of observance. If you must miss a class, an examination, a work assignment, or a project in order to observe a religious holy day, you will be given an opportunity to complete the missed work within a reasonable time after the absence. For questions regarding religious accommodations, please contact the Office of the Dean of Students.

If an observance will affect your coursework, please also submit the [required religious accommodations form](https://studentexperience.utexas.edu/ss/religious-accommodations-form) through Texas Student Experience.

### Student Emergency Services (SES)

Student Emergency Services staff help students and their families during difficult or emergency situations. Assistance includes outreach, advocacy, intervention, support, and referrals to relevant campus and community resources. If you need to be absent from class due to a family emergency, medical or mental health concern, or academic difficulty due to crisis/emergency, and your instructor requires confirmation of your absence, SES can help. They will document your situation and notify your instructors.

For current [class absence notification requests](https://studentexperience.utexas.edu/ss/how-we-can-help/class-absence-notification-requests), contact Texas Student Experience Student Support at [TSEStudentSupport@austin.utexas.edu](mailto:TSEStudentSupport@austin.utexas.edu) or [512-232-3376](tel:+15122323376).

## Readings

We'll read Charles T. Brown's [*Arrested Mobility*](https://press.princeton.edu/books/paperback/9781642833515/arrested-mobility) and Julie Livingston and Andrew Ross's [*Cars and Jails*](https://orbooks.com/catalog/cars-and-jails/) in full, along with selections from Mimi Sheller's [*Mobility Justice*](https://www.versobooks.com/products/753-mobility-justice) and Karel Martens's [*Transport Justice*](https://www.routledge.com/Transport-Justice-Designing-fair-transportation-systems/Martens/p/book/9781315746852). The book links go to the publishers. See the [course calendar]({{ '/calendar/' | relative_url }}) for the chapters, page numbers, and other readings for each week. For materials on [Canvas]({{ site.aux_links.Canvas | first }}), select CRP 384 on your dashboard.
{: #required-links }

Read the assigned material carefully before class and bring a print or accessible digital copy with you. You'll use it for [in-class writing and reflections](#in-class-writing-and-reflections) and discussion. There's no reading response to submit in advance. If you've signed up for a [discussion role](#discussion-roles), keep it in mind as you read.

## Use of laptops, phones, and other devices

Please bring a laptop to class for the R exercises. Before our first lab on **March 4**, follow these [instructions for installing R and RStudio]({{ '/sources/' | relative_url }}). If you anticipate any difficulties accessing a laptop or installing the software, please let me know.

I expect you to be present and engaged during class time. Please turn all cell phones to silent (not vibrate) during class time. To avoid distraction and for the benefit of your fellow students, please refrain from using any electronic devices for non-class material during class time. Research has demonstrated that your knowledge retention will be maximized if you take notes by hand.

### Classroom recording

Under [UT policy HOP 2-9970](https://secure4.compliancebridge.com/utexas/public/getdoc.php?file=2-9970), students must obtain the instructor's permission before making audio or video recordings of class instruction. Students with an approved audio recording accommodation from Disability & Access may record audio under that accommodation.

Class recordings are reserved only for students in this class for educational purposes and are protected under FERPA. The recordings should not be shared outside the class in any form. Violation of this restriction by a student could lead to Student Misconduct proceedings.

## Academic integrity expectations

We will be completing writing assignments for this course. Plagiarism involves using the words or ideas of another person as your own. It is perfectly acceptable to borrow ideas from other scholars. Indeed, this is how scholarship advances. But those words and ideas must be appropriately referenced with a citation and page number, as appropriate. Please use APA format for work prepared for this class. If you are planning to continue in academia, it will be in your interest to learn to use one of the many pieces of citation management software. Zotero is a great option that’s free for everyone.
{: #plagiarism-and-cheating }

If you are not sure what constitutes cheating or plagiarizing, please come see me to discuss.

Students who violate University policy on academic integrity are subject to disciplinary penalties, including the possibility of failure in the course and/or dismissal from the University. Since such dishonesty harms the individual, all students, and the integrity of the University, policies on academic integrity will be strictly enforced. Refer to the [Student Conduct and Academic Integrity website](https://studentexperience.utexas.edu/conduct/student-conduct-processes/standards-of-conduct) for official University policies and procedures on academic integrity.

## Generative artificial intelligence (AI)
{: #generative-artificial-intelligence }

Understanding how and when to use generative AI tools (such as ChatGPT or Claude) is quickly emerging as an important skill for future professionals. That said, if you're just getting started with R, there's a lot to be learned from trying to figure out why a particular piece of code isn't working. I want you to have that experience. Similarly, when we get together on Thursday afternoons, I'm interested in hearing what *you* thought about the readings.

Under [Chapter 11 of UT's Institutional Rules](https://catalog.utexas.edu/general-information/appendices/appendix-c/student-conduct-and-academic-integrity/), students are responsible for upholding academic integrity and the University's honor code. Everyone in the university community is accountable for the work they produce, including any output from AI tools.

**Generative AI is partially permitted in this course.** Here's how the School of Architecture describes limited use.

> The use of generative artificial intelligence tools (or Large Language Models \[LLMs\]) such as CoPilot, UT Spark or ChatGPT in this class:
>
> - …shall be permitted on a limited basis. You will be informed as to the aspects of the assignments for which AI may be utilized and how it may be utilized. You are also welcome to seek my prior-approval to use generative AI on any assignment. In either instance, generative AI should be used with caution and proper citation, as the use of generative AI must be properly attributed. Using generative AI tools without authorization or failing to cite generative AI use according to the citation policy in this course, even where permitted, may constitute a violation of UT Austin’s Institutional Rules on academic integrity and may be referred to student conduct for resolution.

**Until our first class after spring break**, you may not use generative AI for any aspect of this course. That includes the R exercises on March 4 and 11, even though they're ungraded. Please turn off any generative AI features in RStudio or other software that suggest or write code for you.

**Starting in class on Thursday, March 25**, you may use generative AI only to help you write and debug R code. Say you start with 500 bus stops and end up with 525 rows after a spatial join. You could ask for help writing the code to identify which stops show up more than once. I want *you* to figure out why that happened and what, if anything, to do about it.

Throughout the semester, you'll do the readings, prepare for and participate in our discussions, make analytical decisions, interpret your results, and do all of your writing and reflections without AI.

Each time you use AI, tell me which tool you used, what you asked it, what you did with its suggestion and how you verified that the code worked. Include this information in the text of your Quarto document, in comments in your R script, or in a note with your submission. Please use APA format for citations.

Please respect intellectual property rights and keep classmates' work, personal information and nonpublic research data out of AI tools. See [UT's guidance on using generative AI](https://security.utexas.edu/ai-tools).

# Assessments

I'll use your in-class writing, participation, and discussion roles to assess how well you can explain, compare, and critique different ideas about transportation equity and justice. In your final project presentation and report, you'll apply the data science methods we've been working with in class and consider the implications of your analytical choices. Unless I identify an assignment as group work, complete it on your own.

There will be no final exam in this course. For your other classes, see [UT Austin's Spring 2027 Final Exam Schedule](https://registrar.utexas.edu/schedules/272/finals).

## In-class writing and reflections

At the beginning of class, I'll give everyone a prompt about the readings. You'll write a short response on your own. You can consult the readings and your own notes. For example, I might ask, *Can a transit investment narrow the gap in accessibility between two groups and still make the transportation system less just?* Draw on a specific passage, example, or figure from the readings to explain your reasoning.

Occasionally, I'll ask you to write a brief individual reflection at the end of our discussion. I might ask you to revisit your opening response in light of something a classmate said. What did their argument help you see? Where do you still disagree, and why?

You'll turn in both kinds of writing in class. I'll look for specific connections to the readings or our discussion and a clear explanation of how you arrived at your position.

## Participation

After the opening exercise, you'll usually compare responses in small groups. Identify a point of agreement, a disagreement, and a question you'd like the class to take up. We'll use those questions to guide our discussion of key concepts and passages before we debate the authors' arguments and apply them to planning decisions.

On methods weeks, we'll do a **methodological autopsy**. We'll work backward from a paper's findings to the decisions the authors made about what to measure, whose experiences to include, and how to compare groups. Then we'll ask how a different choice might change the conclusions. For example, would the same neighborhoods benefit most from a transit investment if we changed the travel time threshold?

When we have a guest speaker, we'll draw on questions we haven't resolved to guide our conversation with them.

I expect everyone to contribute each week, including when you don't have a discussion role. Listen closely, ask follow-up questions, and make room for others to speak. If you're more comfortable speaking in a small group, that's a good place to try out an idea or help a classmate work through a difficult passage.

## Discussion roles

You'll sign up in advance to take on a discussion role **four times** over the semester. As you read, think about how you'll get your classmates involved. Feel free to flag passages or jot down questions for yourself. You don't need to prepare slides or submit anything ahead of time for your role.

* **Concept Definer** — Choose two key concepts. Ask classmates how they'd define them, then compare their interpretations with how the authors use the terms. Why do the differences matter?
* **Passage Keeper** — Choose two passages worth reading together. Help us find them and invite classmates to interpret them before sharing your own reading. On methods weeks, you can use a figure or table in place of a passage.
* **Skeptic** — Identify an argument, assumption, or analytical choice that deserves closer scrutiny. Explain your concern and invite classmates to defend or challenge the authors' approach.
* **Connector** — Compare one of this week's readings with another reading from the course. Show us where the authors agree or diverge and ask what difference that makes for a planning decision.
* **Wildcard** — Bring in a map, news story, photograph, work of art, or activity that helps us see the readings differently. Give the class a question to explore together.
* **Reporter** — Keep track of the main arguments, disagreements, and unresolved questions, including those that come up with a guest speaker. Open our next class with a brief synthesis and a question worth revisiting.

I'll assess how well you prepared for your role, how closely you engaged with the material, and how you helped classmates develop or reconsider their ideas.

These resources offer tips for developing discussion questions.

* [How to Write Discussion Questions That Actually Spark Discussions](https://www.eduflow.com/blog/how-to-write-discussion-questions-that-actually-spark-discussions)
* [Using Discussion Questions Effectively](https://crlt.umich.edu/using-discussion-questions-effectively)

## Labs

Because there is no formal lab time scheduled for the course, portions of some class periods will be run as traditional lab sessions where students will have an opportunity to work on an applied problem using R and RStudio. We'll use Quarto to keep our code, figures, and explanations together in one document. Labs will provide hands-on experience with the software, data, and methods that are the core of the course. There will be no graded lab submissions. You'll complete the labs for your own edification and to help with the assignments. The lab materials will be cumulative, so if you must miss one due to absence, I strongly suggest that you quickly make it up.

## Final project

We'll write one report as a class, picking up where the [2022 *ATX Transit Report*](https://www.dropbox.com/scl/fi/klm520aoqnulc3j35rw17/ATX-Transit-Report-FINAL.pdf?rlkey=3pvpxpwcumpdkb292syortb2j&dl=0) left off. We'll review what became of its ten recommendations and use two or three analyses of our own to ask how well the region's transportation policies address riders' needs. We'll work through a full draft together on **April 15** and present our findings and recommendations on **Thursday, April 22**.

## Policy on late work

All written work must be turned into Canvas at the date and time noted on the assignment prompt. Work submitted late will receive reduced credit of five points (on a traditional 100-point grading scale) per day or portion of day late, unless prior arrangements have been made with the instructor. If we've agreed on a make-up date for an excused absence or an accommodation, the late policy applies to that date.

## Copyright of student work

Students retain copyright to work created in the School of Architecture but should be aware that the university claims the right to exhibit, display, reproduce, perform, publish, or adapt students’ works for non-commercial assessment, accreditation, and publicity purposes. For example, Design Excellence Award winners may have their work featured on departmental print or online publicity materials.

# Grading

All grades may be adjusted upward or downward depending on the distribution resulting from a particular assessment. Final grades will be based on the following components, weighted as shown:

| Component                        | Weight (%) |
|----------------------------------|------------|
| In-class participation           | 20         |
| In-class writing and reflections | 25         |
| Discussion roles                 | 25         |
| Final project                    | 30         |
| **Total**                        | 100        |

Your final unrounded percentage will be translated into a letter grade using the cutoffs below. For example, 93.5% earns an A-.

| Letter grade | Minimum percentage |
|:-------------|-------------------:|
| A            | 94% |
| A-           | 90% |
| B+           | 87% |
| B            | 84% |
| B-           | 80% |
| C+           | 77% |
| C            | 74% |
| C-           | 70% |
| D+           | 67% |
| D            | 64% |
| D-           | 60% |
| F            | Below 60% |

## Minimum grade

A student must earn a letter grade of C or better for the course to count towards a degree in the School of Architecture. A letter grade of C- will not satisfy degree requirements.

## Q drop policy

**Graduate students.** Consult your graduate adviser before requesting a drop. During university class days 13–20, a Q drop requires approval from your graduate adviser and the graduate dean. After day 20 through the last class day, a Q/F drop also requires the instructor's approval. The instructor determines whether a Q or an F appears on your record. See [graduate add/drop procedures](https://graduate.utexas.edu/navigating/policies/registration/add-drop) and the [Spring 2027 academic calendar](https://registrar.utexas.edu/calendars/26-27).

**Undergraduate students.** If you want to drop a class after the 12th class day, you must execute a Q drop before the Q-drop deadline, which typically occurs near the middle of the semester. Under Texas law, you are only allowed six Q drops while you are in college at any public Texas institution. For more information, see the [One Stop Q Drop Policy Page](https://onestop.utexas.edu/registration-and-degree-planning/registering-for-classes/add-drop-a-course/academic-q-drops/).

# University policies and resources

For a list of important university policies and helpful resources that you may need as you navigate your courses and the university, see the [University Policies and Resources Students Canvas](https://utexas.instructure.com/enroll/TP964H) page. The page includes the language of the University Honor Code, Title IX legal requirements for Texas employees, and information about how to receive support through the office of Disability & Access.
{: #school-and-university-policies }

## Students with disabilities

This class respects and welcomes students of all backgrounds, identities, and abilities. The university is committed to creating an accessible and inclusive learning environment consistent with university policy and federal and state law. Please let me know if you experience any barriers to learning so I can work with you to ensure you have equal opportunity to participate fully in this course.

If you are a student with a disability, or think you may have a disability, and need accommodations please contact Disability & Access (D&A). Please refer to [D&A’s website](https://disability.utexas.edu/) for more information.

If you are already registered with D&A, please deliver your Accommodation Letter to me as early as possible in the semester so we can discuss your approved accommodations and needs in this course.

## SOA CARE counselor

As a School of Architecture student, you must use your time wisely and prioritize. Sometimes, one can start to feel overwhelmed. Stress can lead to lack of motivation, mentally fogginess, or to procrastination. Taking time out to address one’s stress level can help to be more productive in general. Seeking help can be time well-spent. If you or anyone you know is experiencing symptoms of stress, anxiety, depression, academic concerns, loneliness, difficulty sleeping, or any other concern impacting your wellbeing – students are strongly encouraged to reach out to the School of Architecture CARE Counselor. The CARE Program places licensed mental health professionals within the colleges or schools they serve in order to provide better access to mental health support for students who are struggling emotionally and/or academically.

[CARE Counseling at the School of Architecture](https://healthyhorns.utexas.edu/cmhc/care-school-architecture.html), SUTTON 2.126A<br>
Lauren Sanchez, LCSW

To contact Lauren:

- Leave a message with your EID at 512.471.3115
- [Leave a written message](https://utexas.qualtrics.com/jfe/form/SV_0VP3Gp0DqVSl5eC)
- Walk-In Office hour, Wednesdays from 1-2pm – SUTTON 2.126A

Here are some additional supporting resources:

- The Counseling and Mental Health Center (CMHC) \[512.471.3515 &#124; M-F 8-5p\]
- CMHC Crisis Line (512.471.2255 &#124; 24/7)
- My SSP chat (24/7)
- Thrive at UT - free app to enhance well-being
- Mental health & wellness articles
- Classes, workshops, & groups

## Important safety information

### Carrying of handguns on campus
{: .no_toc }

Students in this class should be aware of the following university policies related to Texas’ Open Carry Law:

- Students who hold a license to carry are asked to review the [university policy regarding campus carry](https://www.utexas.edu/campus-carry).
- Individuals who hold a license to carry are eligible to carry a concealed handgun on campus, including in most outdoor areas, buildings and spaces that are accessible to the public, and in classrooms.
- It is the responsibility of concealed-carry license holders to carry their handguns on or about their person at all times while on campus. Open carry is NOT permitted, meaning that a license holder may not carry a partially or wholly visible handgun on campus premises or on any university driveway, street, sidewalk or walkway, parking lot, parking garage, or other parking area.

### Emergency evacuation
{: .no_toc }

The following recommendations regarding emergency evacuation are from the [Office of Emergency Management](https://emergencymanagement.utexas.edu/), 512-232-2114.

- Students should sign up for [Campus Emergency Text Alerts](https://longhornalert.utexas.edu/) at the Office of Emergency Management.
- Occupants of buildings on The University of Texas at Austin campus must evacuate buildings when a fire alarm is activated. Alarm activation or announcement requires exiting and assembling outside.
- Familiarize yourself with all the exit doors of each classroom and building you may occupy. Remember that the nearest exit door may not be the one you used when entering the building.
- Students requiring assistance in evacuation shall inform their instructor in writing during the first week of class.
- In the event of an evacuation, follow the instructions of faculty or class instructors. Do not re-enter a building unless given instructions by the following: Austin Fire Department, The University of Texas at Austin Police Department, or Fire Prevention Services office.
- For more information, please visit the [Office of Emergency Management](https://emergencymanagement.utexas.edu/).

# Course outline

Select a topic below to see that week's readings and activities on the [course calendar]({{ '/calendar/' | relative_url }}).

| Week | Thursday | Topic |
|:-----|:---------|:------|
{% for module in site.modules -%}
{% assign parts = module.title | split: '&mdash;' -%}
| {{ forloop.index }} | {{ parts | first }} | [{{ parts | last }}]({{ '/calendar/' | relative_url }}#{{ module.title | slugify }}) |
{% endfor %}
