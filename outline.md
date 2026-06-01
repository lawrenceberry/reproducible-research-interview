# Interview

*As part of the interview, we would be grateful if you could prepare a short presentation (maximum 15 minutes) covering the following:*

## About myself

* PhD student at the Institute of Astronomy
  * Cosmology w/ machine learning
* Why am I interested in teach a course on reproducible research?
  * I actually did my undergrad in engineering, and then worked for 5 years in industry.
  * First as a software engineer and then a machine learning engineer.
  * I worked in a big team of 200 people, all working on a single codebase - something in the industry we call a "monorepo".
  * So I became very familiar with tools for working with many collaborators, like:
    * git and GitHub for version control
    * pytest and other tools for software testing - unit and integration tests - in Python
    * Jenkins and GitHub actions for CI/CD
    * documentation tools like mkdocs and sphinx
    * processes for tracking ideas and progress like kanban boards.
* We needed these tools because we were many people working on shared code, and that code had to be 100% reliable. If something broke or there were bugs, that cost the business money.
  * i.e. the code had to be reliable and mistake-free.

## Why do we need this course?

* So when I saw the invitation for proposals for a course on reproducible research including terms like git, CI/CD, I thought - this is something I am very interested and have a lot of experience in.
  * And I think it's something we don't use enough of in academia.
  * Our code also needs to be reliable and mistake-free - if your results are dependent on some code that someone else can't run or is in some way incorrect - at worst that can impact the validity of your scientific results, but at best it impacts others' perception of the validity of your results.
  * Often that's because we are working in small teams, but that's changing. Groups are getting larger, scientific and engineering codes are getting more complex.
  * And most of all: we now have AIs.
    * These are essentially at the level of junior collaborators on scientific projects now.
    * If they are at the level of a junior collaborator, then we should treat them as such when baking them into our research process.
* That's why I propose a course which teaches the basics of how to develop reliable and mistake-free code using version control, software testing and CI/CD tools, with particular emphasis on how we can use these tools to collaborate with and make better use of AIs.

## Proposed syllabus

*An overview of the proposed syllabus for your course*
*A detailed bullet-point teaching plan/syllabus outlining the topics and concepts that would be covered as part of the course*

Title: Rapid yet reliable research in the age of AI

Summary: Thanks to AI tools, it has never been easier to draft papers from bullet points, write code from ideas, and translate raw data into visual plots for publication. However, this accelerated pace of work means it has also never been easier to accidentally break your code, or lose salient points in your writing. In this course, we will focus on how to use version control tools, and a software practice known as test-driven development, to make the most effective use of AI tools - steering it to do what we intend, and prevent it from breaking or deleting our previous work.

Duration: ~6 hours

Target audience: researchers using quantitative methods e.g. computational simulations, data analysis and statistical inference methods

High level overview:
1. The blessings and pitfalls of AI-assisted research: how LLMs can accelerate your research workflow if you use them well, but also slow you down if you use them badly.
2. An intro to Linux/UNIX: making sure we understand what the commands LLMs are invoking on our computers do.
3. Test driven development: using pytest to reliably reproduce your results, and keep AIs on the rails.
4. Effective use of version control: keeping a record and collaborating with others (including AIs) using git and GitHub.
5. Keeping your code fresh: using continuous integration and development practices to make sure others’ can run your code and reproduce your results in the future.
6. Bringing it all together with showyourwork: an integrated out-of-the-box open source tool for reproducible research using all the techniques we have learned so far.

## Format

* Mixed - online and in-person

Delivery format: in person with laptops, though content can also be recorded for later viewing. The workshops will be broken into 6 one-hour sessions. Each session shall start with a 20 minute intro to a particular topic (see below) and the key terminology one would need to approach the rest of the learning of that topic independently (sometimes the greatest barrier to self-study is unfamiliarity with a particular word or concept). This will be followed by a 40 minute guided coding workshop. For the duration of the course students will fork a GitHub repo, which will contain the instructions and boilerplate needed for the 6 one-hour sessions, along with slides, extra learning material, and links to relevant sources of information. The content will focus on Python, but some of the tools used like git, and some of the concepts including pytest and CI/CD, will be widely applicable regardless of programming language.

## Pre-requisites

* Laptop
* Internet
* GitHub account
* LLM API (TBD)

## Demonstration

*A short demonstration of how you teach.*
