Welcome to the questionnaire-auto-tests-demo-with-cucumber wiki!

# ANSWERS TO QUESTIONS ABOUT TESTING PROCESS/MINDSET: 

***Without making reference to documents or procedures, explain what it is that testers do* ** 

Testers are champions for quality on product development teams in all phases of the build cycle from product inception through to post production release. Testers can contribute to quality outcomes in a number of ways (not limited to): 
- ‘test’ requirements during project scoping / story carding / kick offs. By raising concerns with requirements or highlighting edge cases early in the dev process, some bugs can be prevented, thereby reducing the overheads on the team
- provide early feedback on usability, quality and performance of a product prior to its release
- test products using exploratory, automated & manual techniques to cover functional and non functional requirements to ensure quality products are released to customers that fulfil the needs of the business and its users
- write, commit & maintain tests in the code base for ongoing assurance
- test documentation, such as requirements, user guides or training materials. Testers work closely with products at low level detail, and have a sharp eye for detecting issues or improvements with this kind of documentation
- influence teams to ensure that quality is a mindset at all levels of the SDLC 
- troubleshoot issues found during the testing phase and post release to help solve problems
- maintain test environments and implement tools to enable testing to be performed efficiently and effectively
- provide subject matter expertise
- support & protect their teams

***Why do we have testers?*  **

With a focus on quality, testers help to build and protect the reputation of companies (and their teams) by contributing to the release of quality products that are secure, performant, usable & meet (if not exceed) the needs of all types of users. Testers are adaptable and can make a positive contribution to many areas of a project, even outside of testing.   


***What does a good software development process look like?* ** 

Depending on the makeup of the people involved on the team, a good process may include: 
- close collaboration & feedback loops between IT and business throughout the SDLC
- close collaboration between testers and development (& project management/product management/business analysts where relevant) in order to build quality software
- software development includes unit tests, integration tests & acceptance tests in the code base, integrated with the build server for regular execution
- automated deployments
- regular product demonstrations during the build process
- feedback during the build phase from stakeholders can re-define the requirements in order to build the best overall product
- the team releases a product that delivers value

***How should testers and developers work together?*  **

- testers can help to support the development process by analysing requirements, contributing to acceptance criteria/definition of done criteria, testing the product, writing reliable automated tests, writing tests for automated deployment, supporting devs with domain knowledge, protecting the devs from releasing unknown bugs to production.   

All of these tasks can be undertaken by a tester with close collaboration & feedback between testers and developer(s).  Additionally, testers and devs can pair program to share skills/expertise where required. Where devs are performing testing, testers can ‘test’ the tests to fine tune them or to see if further coverage is required.   

***What are the most important skills that testers should have?* ** 

- soft skills: excellent communication, collaboration, diplomacy, tact, empathy, persistence 
- excellent scripting skills, good programming knowledge/skills, excellent understanding of efficient ways to test a system
- excellent analytical skills, and ability to think outside the box, curious & determined nature, methodical, attention to detail
- ability to prioritise & see the big picture
- ability to learn

# PRACTICAL TASK

This repo is created to demo some automated test cases related to the following task: 

This is an exercise in test design. The text below describes a set of rules for completing a part of a form and determining who the applicant’s parent is.
There are three deliverables:

* Create a representation of the rules (ie. The rules to determine who is a parent for the purposes of the form that this question is taken from) in whichever format you prefer.
* Provide a set of test cases/conditions that fully exercise the rules in whatever format you like.
* Provide a copy of your working notes.

Step Four: Who is considered a parent in this step?

Read these notes to determine who is considered a parent for purpose of this form. Answer all questions in Step Four about them, even if you do not live with them.
Are you an orphan, or are you or were you (until age
18) a ward/dependent of the court? If Yes, skip Step
Four. If your parents are both living and married to each other, answer the questions about them. If your parent
is widowed or single, answer the questions about that parent. If your widowed parent is remarried as of today, answer the questions about that parent and the person who your parent married (your stepparent). If your parents are divorced or separated, answer the questions about the parent you lived with more during the past 12 months. (If you did not live with one parent more than the other, give answers about the parent who provided more financial support during the last 12 months, or during the most recent year that you actually received support from a parent.) If this parent is remarried as of today, answer the questions on the rest of this form about that parent and the person whom your parent married (your stepparent).