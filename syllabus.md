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

Thursdays, 2–5 p.m. in Sutton Hall 3.126.

**Instructor** — Alex Karner. The best way to reach me is by email at [alex.karner@utexas.edu](mailto:alex.karner@utexas.edu).

**Office hours** — Wednesdays from 1 to 3 p.m. or by appointment. [Schedule a meeting](https://calendar.google.com/appointments/schedules/AcZssZ3AKeJnQLNZ5Lj2Twn5C_Fd77sJfrjQceeRNheMlG0vFQ1CkID9lgB9P5lYwRjHwYukt9FL1eP-).

**Prerequisites** — Enrollment requires graduate standing and the consent of your graduate adviser. No prior programming experience is required.

## Table of contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

# Overview

Transportation equity means different things to different people. Over the past 10 years, academic and applied research on the topic has exploded. New terms like transport justice and mobility justice have emerged with different diagnoses of the problem and recommendations for solutions. At their core, these different perspectives all desire similar outcomes--fair transportation systems that connect people to the opportunities they need to lead a meaningful life. But their emphases on process versus outcomes, historical injustice versus future-oriented planning, and the scale of analysis all differ substantially. 

In this course, we will engage with these emerging questions and debates while honing our skills in data science and quantitative reasoning. I've been working in the areas of transportation equity and justice analysis for over 10 years and I have the overwhelming sense that our methods have stagnated, not because of a lack of sophisticated data or methods but because academics and practitioners generally don't use advances in theory to inform their methods and analyses. In our course, we will begin to rectify this problem. 

The course will operate as an applied research seminar, blending in-class discussion, written reflections, GIS lab work, fieldwork, and guest speakers. I do not plan to offer traditional lectures very much, although I will elaborate on key concepts during our discussion time. 

# Learning objectives

Upon completing this course, students will have acquired new skills (and solidified existing ones) through in-class discussion and debate, applied data science exercises, reading responses, and a synthetic final project.

Specifically, the course has several broad categories of learning objectives. These include those related to defining, applying, and critically engaging with key equity and justice theories and concepts as well as others that are focused more on geographic information systems (GIS) and GIScience data and methods. 

## Transportation equity, transportation justice, and mobility justice
We will engage with the emerging literature on mobility justice and place it within the context of earlier work on transportation equity and justice. Specifically, we will:

- Articulate and compare key contemporary ideas about transportation justice and equity
- Problematize standard engineering approaches to transportation planning and transportation equity
- Describe how public transit (and transportation in general) is political
- Motivate public engagement work in notions of dignity and repair
- Compare and contrast different methods for achieving equity and justice

## GIS/GIScience

In addition to covering the transportation and mobility justice literature, we will learn contemporary analytical methods for evaluating integrated transportation and land use systems using the programming language Python. Specifically, we will: 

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

* Python to calculate service areas, travel times, and routes and conduct equity analysis.
* OpenStreetMap as a source of free, readily accessible data with which to build routable networks.
* General Transit Feed Specification (GTFS) data to represent transit networks and travel times by public transit within a GIS-T framework.
* The US Census Bureau and tidycensus as valuable sources of demographic, employment, and transportation information.
* Other software, tools, and data according to student interest.
* General programming and GIS best practices.

Students will also gain invaluable experience with data management and programming including:

- Troubleshooting and resolving challenging problems that arise when using a particular piece of software or developing your own scripts.
- Writing elegant and well-commented scripts and code.
- Acquiring, organizing, and managing large amounts of data and complex analyses.

# Course expectations and policies

## Texas Senate Bill 17

[Texas Senate Bill 17](https://capitol.texas.gov/tlodocs/88R/billtext/pdf/SB00017F.pdf#page=3) specifically exempts academic course instruction from the restrictions in Section 51.3525(b)(1). In our class, students should not feel the need to censor their speech pertaining to topics including, but not limited to, race and racism, structural inequality, LGBTQIA+ issues, or diversity, equity, and inclusion.

## Teaching modality

This class will meet in person.

## Attendance

My expectation is that you'll attend all class sessions. I'll take attendance each week and keep track of absences and late arrivals. I will consider your attendance record when assigning participation grades.

If you need to miss a class, you must **check in with me by email beforehand**. Please do the same if you know you're going to be late. If an emergency prevents you from getting in touch with me beforehand, please do so as soon as you can. Students alone are responsible for any material missed during absences.

In addition to factoring into your participation grade (20% of your final grade), unexcused absences can lower your final letter grade under the [School of Architecture's attendance policy](#class-attendance). Please see that policy for details regarding late arrivals, excused absences and making up missed work.

## Readings

There is no assigned textbook for this course. All readings are available either on Canvas or are linked to from the [course calendar]({{ '/calendar/' | relative_url }}). I have chosen the readings carefully. Their number varies by week, depending on whether we are focusing on discussion or will be getting into more data work. Carefully reading the assigned material before class is vitally important. (See further information in the assessments section below.)

## Use of laptops, phones, and other devices

Please bring a laptop to class for the Python exercises. We'll be using [Google Colab](https://colab.research.google.com/), so you'll need an internet connection and a web browser. If you anticipate any difficulties accessing a laptop, please let me know.

I expect you to be present and engaged during class time. Please turn all cell phones to silent (not vibrate) during class time. To avoid distraction and for the benefit of your fellow students, please refrain from using any electronic devices for non-class material during class time. Research has demonstrated that your knowledge retention will be maximized if you take notes by hand.

## Plagiarism and cheating

We will be completing writing assignments for this course. Plagiarism involves using the words or ideas of another person as your own. It is perfectly acceptable to borrow ideas from other scholars. Indeed, this is how scholarship advances. But those words and ideas must be appropriately referenced with a citation and page number, as appropriate. Please use APA format for work prepared for this class. If you are planning to continue in academia, it will be in your interest to learn to use one of the many pieces of citation management software. Zotero is a great option that’s free for everyone.

Please see the [academic integrity expectations](#academic-integrity-expectations) below. If you are not sure what constitutes cheating or plagiarizing, please come see me to discuss.

## Large language models and artificial intelligence (AI)
{: #ai-switch }

Understanding how and when to use generative AI tools (such as ChatGPT or Claude) is quickly emerging as an important skill for future professionals. That said, if you're just getting started with Python, there's a lot to be learned from trying to figure out why a particular piece of code isn't working. I want you to have that experience. Similarly, when we get together on Thursday afternoons, I'm interested in hearing what *you* thought about the readings.

**The Switch.** For the first part of the semester, you may not use generative AI for any aspect of this class. This includes doing the readings, annotating them in Perusall, preparing for and participating in our discussions, and working through the Python exercises (including the ungraded ones). Please turn off any generative AI features that suggest or write code for you.

I'll let you know in writing when we make the Switch. From that point on, you may use generative AI for **specific coding tasks that I identify in writing**. If I haven't explicitly said you can use it for a particular task, you should assume you can't. You still may not use generative AI for the readings, discussions or written portions of assignments.

You are fully responsible for the information you submit based on a generative AI query (such that it does not violate academic honesty standards, intellectual property laws, or standards of non-public research you are conducting through coursework). Your use of generative AI tools must be properly documented and cited for any work submitted in this course.

Each time you use AI for one of these coding tasks, include a Markdown cell in your notebook telling me which tool you used, what you asked it, what you did with its suggestion and how you verified that the code worked. If you're submitting something other than a notebook, include this information with your submission. Please use APA format for citations. See the [university and School of Architecture policy](#generative-artificial-intelligence) below.

# Assessments

The student assessments for this course will involve a mix of in-class participation, formal presentations, written reading responses, and a final project presentation and report. Some of these will be completed in groups, but unless explicitly identified as group work, all work is to be completed by you alone. I'll use your reading responses and our in-class discussions to assess how well you can articulate and compare different ideas about transportation equity and justice. In your final project, you'll apply the data science methods we've been working with in class and consider the implications of your analytical choices.

There will be no final exam in this course.

## Participation

I encourage active and constructive participation from students during class time. Since you are all graduate students with interests in transportation planning, GIS, and justice, I expect that you will have strong opinions about which data and methods should be used to best address transportation planning challenges and how we should understand contemporary transportation justice challenges. Our readings will also provide fodder for discussion. 

Please share your opinions during class while being respectful of other students’ opinions and time. We will sometimes have structured in-class participation activities involving small group discussions combined with reporting back to the larger class. Students are expected to be active and engaged during these times. These activities are designed to provide students who are less comfortable speaking in a large group the opportunity to be heard and to solidify key learning objectives through deeper student engagement. Your attendance will also factor into your participation grade. 

## Discussion roles

To facilitate our discussion of the various course readings, all students will take on structured discussion roles during each class period. You will sign up for four slots throughout the course of the semester. Each class will have five or six students taking on the following roles:

* **Concept Definer:** Come to class with two key concepts from the reading identified and definitions written out that you can read to us.
* **Passage Keeper:** Come to class with two passages in the reading identified for further discussion and will be prepared to summarize them in plain language to the class.
* **Comment Identifier:** Come to class with 2 exceptional and thought-provoking Perusall comments identified that we should further discuss. Feel free to respond to these comments on Perusall before class and let us know what you want to discuss.
* **Reporter:** Write down the major themes discussed in class. At the beginning of the following class, you will give the class a 5-minute summary of what we discussed last time.
* **Wildcard:** Bring in something creative to liven up our discussion. Connections of our reading to art, fiction, popular culture, policy, etc. are encouraged (as are cakes, cookies, etc).
* **Passage Keeper 2** (as needed).

Prior to class on Thursday, you will post material related to your discussion role to our shared Google Slides deck.

## Perusall reading responses

You will complete short reading assignments prior to class using [Perusall]({{ site.aux_links.Perusall | first }}). Perusall is a "social e-reader." Each week, I'll load your readings and sometimes other media into a Perusall assignment. You'll log in and create annotations in each document. These annotations can address things that you agree or disagree with, questions you have about the material, or responses to the annotations created by your classmates.

The Perusall assignment is in lieu of a more typical reading response, so I expect that each week you'll create at least 2-3 annotations per piece. Here's a short video on [Perusall basics](https://www.youtube.com/watch?v=O1mW_TXtd-c&ab_channel=MaggieGover).

You might find these tips for formulating good discussion questions helpful:

* [How to Write Discussion Questions That Actually Spark Discussions](https://www.eduflow.com/blog/how-to-write-discussion-questions-that-actually-spark-discussions)
* [Using Discussion Questions Effectively](https://crlt.umich.edu/using-discussion-questions-effectively)


## Labs

Because there is no formal lab time scheduled for the course, portions of some class periods will be run as traditional lab sessions where students will have an opportunity to work on an applied problem using Python and related software. Labs will provide hands-on experience with the software, data, and methods that are the core of the course. There will be no graded lab submissions; you will complete them for your own edification and to help with completing the assignments. The lab materials will be cumulative, so if you must miss one due to absence, I strongly suggest that you quickly make it up.

## Final project

You'll present the results of your final project in class on **Thursday, April 22**. Details forthcoming.

# Policy on late work

All written work must be turned into Canvas at the date and time noted on the assignment prompt. Work submitted late will receive reduced credit of five points (on a traditional 100-point grading scale) per day or portion of day late, unless prior arrangements have been made with the instructor. If we've agreed on a make-up date for an excused absence or an accommodation, the late policy applies to that date.

# Grading

All grades may be adjusted upward or downward depending on the distribution resulting from a particular assessment. Final grades will be based on the following components, weighted as shown:

| Component                 | Weight (%) |
|----                       | ----      |
| In-class participation    | 20        |
| Perusall reading responses| 25        |
| Discussion roles          | 25        |
| Final project             | 30        |
| **Total**                 | 100       |

Your final unrounded percentage will be translated into a letter grade using the cutoffs below. For example, 93.5% earns an A-. The [School of Architecture attendance policy](#class-attendance) applies to the resulting letter grade.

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

# Course outline

Please see the [course calendar]({{ '/calendar/' | relative_url }}) for the readings and other materials associated with each class period.

| Thursday | Topic |
|:---------|:------|
{% for module in site.modules -%}
{% assign parts = module.title | split: '&mdash;' -%}
| {{ parts | first }} | {{ parts | last }} |
{% endfor %}

---

# School and university policies

## CLASS ATTENDANCE
{: .no_toc #class-attendance }

<u>Punctual and regular attendance is mandatory.</u> Participation within the course is expected. With three (3) unexcused absences, your final grade for the course will be lowered by a full letter grade. The final grade will be lowered by a full letter grade for each unexcused absence thereafter. Aside from religious observances, absences are only excused with written documentation of a medical issue or family emergency. You are responsible for completing work missed due to excused absences and initiating communication with the instructor to determine due dates.

If a student is late (5 minutes after the start of class) three (3) times, it will be counted as one (1) unexcused absence. Students should notify the instructor prior to class if lateness or absence is known in advance. Students must notify instructors directly regarding lateness or absences; Asking a classmate to inform the instructor is not acceptable.

## MINIMUM GRADE
{: .no_toc }

A student must earn a letter grade of C or better for the course to count towards a degree in the School of Architecture. A letter grade of C- will not satisfy degree requirements.

## ACADEMIC INTEGRITY EXPECTATIONS
{: .no_toc #academic-integrity-expectations }

Students who violate University policy on academic integrity are subject to disciplinary penalties, including the possibility of failure in the course and/or dismissal from the University. Since such dishonesty harms the individual, all students, and the integrity of the University, policies on academic integrity will be strictly enforced. Refer to the [Student Conduct and Academic Integrity website](https://studentexperience.utexas.edu/conduct/student-conduct-processes/standards-of-conduct) for official University policies and procedures on academic integrity.

## GENERATIVE ARTIFICIAL INTELLIGENCE
{: .no_toc #generative-artificial-intelligence }

Under [Chapter 11 of UT's Institutional Rules](https://catalog.utexas.edu/general-information/appendices/appendix-c/student-conduct-and-academic-integrity/), students are responsible for upholding academic integrity and the University's honor code. Everyone in the university community is accountable for the work they produce, including any output from AI tools.

**Generative AI is partially permitted in this course.** For this seminar, the prior approval mentioned below applies only to specific coding tasks I authorize in writing after [the Switch](#ai-switch).

The use of generative artificial intelligence tools (or Large Language Models \[LLMs\]) such as CoPilot, UT Spark or ChatGPT in this class:

- …shall be permitted on a limited basis. You will be informed as to the aspects of the assignments for which AI may be utilized and how it may be utilized. You are also welcome to seek my prior-approval to use generative AI on any assignment. In either instance, generative AI should be used with caution and proper citation, as the use of generative AI must be properly attributed. Using generative AI tools without authorization or failing to cite generative AI use according to the citation policy in this course, even where permitted, may constitute a violation of UT Austin’s Institutional Rules on academic integrity and may be referred to student conduct for resolution.

Follow the [disclosure and citation instructions](#ai-switch) for every permitted use. Do not enter classmates' work, personal information or nonpublic research data into an AI tool. See [UT's guidance on using generative AI](https://security.utexas.edu/ai-tools).

## RELIGIOUS HOLY DAYS
{: .no_toc }

By [UT Austin policy](https://catalog.utexas.edu/general-information/academic-policies-and-procedures/attendance/), you must notify me of your pending absence for a religious holy day as far in advance as possible of the date of observance. If you must miss a class, an examination, a work assignment, or a project in order to observe a religious holy day, you will be given an opportunity to complete the missed work within a reasonable time after the absence. For questions regarding religious accommodations, please [contact](https://studentexperience.utexas.edu/ss/religious-accommodations-form) the Office of the Dean of Students.

If an observance will affect your coursework, please also submit the [required religious accommodations form](https://studentexperience.utexas.edu/ss/religious-accommodations-form) through Texas Student Experience.

## CLASSROOM RECORDING
{: .no_toc }

Under [UT policy HOP 2-9970](https://secure4.compliancebridge.com/utexas/public/getdoc.php?file=2-9970), students must obtain the instructor's permission before making audio or video recordings of class instruction. Students with an approved audio recording accommodation from Disability & Access may record audio under that accommodation.

Class recordings are reserved only for students in this class for educational purposes and are protected under FERPA. The recordings should not be shared outside the class in any form. Violation of this restriction by a student could lead to Student Misconduct proceedings.

## Q DROP POLICY
{: .no_toc }

**Graduate students.** Consult your graduate adviser before requesting a drop. During university class days 13–20, a Q drop requires approval from your graduate adviser and the graduate dean. After day 20 through the last class day, a Q/F drop also requires the instructor's approval. The instructor determines whether a Q or an F appears on your record. See [graduate add/drop procedures](https://graduate.utexas.edu/navigating/policies/registration/add-drop) and the [Spring 2027 academic calendar](https://registrar.utexas.edu/calendars/26-27).

**Undergraduate students.** If you want to drop a class after the 12th class day, you must execute a Q drop before the Q-drop deadline, which typically occurs near the middle of the semester. Under Texas law, you are only allowed six Q drops while you are in college at any public Texas institution. For more information, see the [One Stop Q Drop Policy Page](https://onestop.utexas.edu/registration-and-degree-planning/registering-for-classes/add-drop-a-course/academic-q-drops/).

## COPYRIGHT OF STUDENT WORK
{: .no_toc }

Students retain copyright to work created in the School of Architecture but should be aware that the university claims the right to exhibit, display, reproduce, perform, publish, or adapt students’ works for non-commercial assessment, accreditation, and publicity purposes. For example, Design Excellence Award winners may have their work featured on departmental print or online publicity materials.

## SOA CARE COUNSELOR
{: .no_toc }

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

## UNIVERSITY POLICIES AND RESOURCES
{: .no_toc }

For a list of important university policies and helpful resources that you may need as you navigate your courses and the university, see the [University Policies and Resources Students Canvas](https://utexas.instructure.com/enroll/TP964H) page. The page includes the language of the University Honor Code, Title IX legal requirements for Texas employees, and information about how to receive support through the office of Disability & Access.

## STUDENTS WITH DISABILITIES
{: .no_toc }

This class respects and welcomes students of all backgrounds, identities, and abilities. The university is committed to creating an accessible and inclusive learning environment consistent with university policy and federal and state law. Please let me know if you experience any barriers to learning so I can work with you to ensure you have equal opportunity to participate fully in this course.

If you are a student with a disability, or think you may have a disability, and need accommodations please contact Disability & Access (D&A). Please refer to [D&A’s website](https://disability.utexas.edu/) for more information.

If you are already registered with D&A, please deliver your Accommodation Letter to me as early as possible in the semester so we can discuss your approved accommodations and needs in this course.

## STUDENT EMERGENCY SERVICES (SES)
{: .no_toc }

Student Emergency Services staff help students and their families during difficult or emergency situations. Assistance includes outreach, advocacy, intervention, support, and referrals to relevant campus and community resources. If you need to be absent from class due to a family emergency, medical or mental health concern, or academic difficulty due to crisis/emergency, and your instructor requires confirmation of your absence, SES can help. They will document your situation and notify your instructors.

For current [class absence notification requests](https://studentexperience.utexas.edu/ss/how-we-can-help/class-absence-notification-requests), contact Texas Student Experience Student Support at [TSEStudentSupport@austin.utexas.edu](mailto:TSEStudentSupport@austin.utexas.edu) or [512-232-3376](tel:+15122323376). A notification documents your situation. Contact me directly to discuss missed work.

## IMPORTANT SAFETY INFORMATION
{: .no_toc }

### Carrying of Handguns on Campus
{: .no_toc }

Students in this class should be aware of the following university policies related to Texas’ Open Carry Law:

- Students who hold a license to carry are asked to review the [university policy regarding campus carry](https://www.utexas.edu/campus-carry).
- Individuals who hold a license to carry are eligible to carry a concealed handgun on campus, including in most outdoor areas, buildings and spaces that are accessible to the public, and in classrooms.
- It is the responsibility of concealed-carry license holders to carry their handguns on or about their person at all times while on campus. Open carry is NOT permitted, meaning that a license holder may not carry a partially or wholly visible handgun on campus premises or on any university driveway, street, sidewalk or walkway, parking lot, parking garage, or other parking area.

### Emergency Evacuation
{: .no_toc }

The following recommendations regarding emergency evacuation are from the [Office of Emergency Management](https://emergencymanagement.utexas.edu/), 512-232-2114.

- Students should sign up for [Campus Emergency Text Alerts](https://longhornalert.utexas.edu/) at the Office of Emergency Management.
- Occupants of buildings on The University of Texas at Austin campus must evacuate buildings when a fire alarm is activated. Alarm activation or announcement requires exiting and assembling outside.
- Familiarize yourself with all the exit doors of each classroom and building you may occupy. Remember that the nearest exit door may not be the one you used when entering the building.
- Students requiring assistance in evacuation shall inform their instructor in writing during the first week of class.
- In the event of an evacuation, follow the instructions of faculty or class instructors. Do not re-enter a building unless given instructions by the following: Austin Fire Department, The University of Texas at Austin Police Department, or Fire Prevention Services office.
- For more information, please visit the [Office of Emergency Management](https://emergencymanagement.utexas.edu/).

## REQUIRED LINKS
{: .no_toc }

- [UT Austin's Spring 2027 Final Exam Schedule](https://registrar.utexas.edu/schedules/272/finals)
- [Canvas]({{ site.aux_links.Canvas | first }}) — select CRP 384 from your dashboard.
