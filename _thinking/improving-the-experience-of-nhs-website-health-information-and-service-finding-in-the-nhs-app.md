---
title: "Improving the experience of NHS website health information and service finding in the NHS app"
date: 2026-06-05
order: 15
description: "We’ve been testing ways to improve user journeys that include both the NHS app and NHS website, with a focus on how people find general health information or NHS services."
---

[Read the original (including images!) on the NHS app design history site.](https://design-history.nhsapp.service.nhs.uk/navigation/2026/06/health-info-service-finding-experience/)

We’ve been testing ways to improve user journeys that include both the NHS app and NHS website, with a focus on how people find general health information or NHS services.

## Why we’re doing this work

Earlier this year, we posted about our exploration into how [NHS app users experience NHS website information and tools]({{ '/thinking/exploring-how-nhs-app-users-experience-nhs-website-information-and-tools/' | relative_url }}).

We found that:

- some people, including those with different access needs and levels of digital confidence, did not understand what “Health A to Z” meant, or what would happen when they selected it on the homepage of the app’s new information architecture
- people sometimes struggle to tell the difference between personal app “top tasks” and general NHS information that can be accessed within the app
- NHS website pages accessed from the app include navigation that sometimes distracts people, misleads them, or leaves them stuck on the website
- analytics data is easier to gather when content is consistently integrated in a web view pattern, instead of the overlay pattern
- passing patient data from the app into the website works best with the web view integration pattern

We set out to improve journeys that include the NHS app and the NHS website by considering clarity and positioning of signposting and optimising the experience of the website for app users.

## What we did and what we learned

We tested the following hypotheses through a mixed-method research approach, including remote unmoderated and moderated in both lab and pop-up testing settings, with prototypes of the [new app information architecture](https://design-system.nhsapp.service.nhs.uk/patterns/the-structure-of-the-nhsapp/) and the fully [native app](https://design-history.nhsapp.service.nhs.uk/native/).

### A clearer label for the “Health A to Z” link

Hypothesis: If the label clearly explains the benefit, users will know what to expect when they select the link.

We tested changing the label from “Health A to Z” to “Get health information and advice”. We learned that:

- most users understood this label and knew what to expect
- it was less clear for some people with English as an additional language, but still clearer than “Health A to Z"

### A heading to separate personal app top tasks and links to general information

Hypothesis: Adding a heading above the top tasks will help users understand the difference between top tasks and general health information.

We tested adding a heading above top tasks, “Your health”. We learned that:

- this helped many users understand what was personal to them and what was general information
- in pop-up research, people were less likely to notice the heading

This was helpful insight, but we’re also mindful that in our testing we didn’t start the journey at the NHS login stage, which might be an indicator to users that the options on the app homepage are personal to them without a “Your health” heading.

### Links to contextual general information within app “top task” hubs

Hypothesis: Providing links to general health information within App hubs and sub‑hubs enables users to learn about their condition, medication, or test results without leaving the task they’re trying to complete.

We tested a contextual link to “Get conditions information and advice” within the app’s Health conditions hub, a link to “Get medicines information and advice” in the Prescriptions hub and a link to “Get information and advice on tests and treatments” in the Test results hub. All links routed users to the relevant “A to Z” section within the “Health A to Z” hub on the NHS website.

We learned that:

- users seemed to miss the contextual links within app hubs, resulting in low task completion
- users expected any links to more information to be more specific and integrated into their health record information (for example, they expected to be able to click on the name of a condition in their record to find out more about it)
- contextual links to general information within app hubs do not appear to benefit the user experience

We decided not to experiment further with this hypothesis at this time, although providing more specific and better integrated supportive information within health records is something we plan to explore later.

### Changes to the Health A to Z hub page for app users

Hypothesis: Adding a reference to the content being from the NHS, a search bar and improved components will help users trust the content and complete tasks more easily.

We tested ideas to make it easier for app users to find what they need once they reach the Health A to Z landing page, including:

- adding an in-page search bar
- changing the card layout, link text and hierarchy
- adding “lede text” (intro text) that included a reference to the information being provided by the NHS

We learned that:

- the lede text was mostly unnoticed – but users still trusted the information due to it being linked to from within the NHS app
- search helped people get to the right information more quickly
- users were more likely to read headings and descriptions in the “secondary card” design

### Changes to the service finding hub page to maintain design consistency between website pages accessed in the app

Hypothesis: Making the “Find services near you” page consistent with the Health A to Z page design will not reduce usability or accessibility.

We tested aligning the Find services landing page with the Health A to Z landing page design (for example, by using “secondary card” links with descriptions), to make the experience more consistent.

We learned that:

- most users could complete service finding tasks first time
- descriptions helped some people choose the right option, such as for a physiotherapy

### An updated “app integration pattern” for NHS website content and services in the app

Hypothesis: Removing, simplifying or amending global website navigation elements when NHS website pages are accessed in the app will help app users navigate through the content and complete their task.

All the prototypes we tested with had the following changes from the standard website version of the pages:

- suppressed header (including suppression of the NHS logo, “My account” log in, search bar and site navigation links)
- simplified footer (so that only essential links are shown)
- breadcrumbs re-labelled as “back” links that took users to the previous page in their browsing history

We learned that:

- users didn’t miss the lack of the site header – in the case of the “Health A to Z” landing page, adding search into the page itself helped make up for the loss of search bar in the header
- users didn’t interact with the simplified site footer (although we’ve seen from analytics that many users do click on these links when the full footer is shown)
- users naturally used the “back” breadcrumb links when they wanted to return to their previous page (or return to the app)

## Our recommendations

### Recommendations for the NHS app

- Change the “Health A to Z” label on the app homepage to “Get health information and advice”, because it set clearer expectations for most users. This recommendation is dependent on the website page linked to has the same page title
- Add “Your health” above the primary navigation list of “top tasks” on the app homepage. Although not everyone noticed it, particularly in pop-up research, it helped users tell personal and general content apart, and improved task outcomes in testing

### Recommendations for the NHS website

- Proceed with the delivery of app‑optimised Health A to Z and service finding landing pages, because clearer layouts and search functionality improved user experience
- As part of new “Design and deliver for NHS app user” guidance for NHS website product teams, all website products are to implement a specific [“app integration pattern”](https://github.com/nhsuk/nhsapp-frontend/issues/450), reducing misleading links, distractions, and dead ends when pages are accessed in the app. The integration pattern includes:
  - hiding the NHS website header when the website is accessed in the app (keep the cookie banner)
  - replacing the website breadcrumb with an app-style “Back” link that goes to the previous page (or back to the app)
  - using a smaller footer with fewer links, such as the accessibility statement, terms and conditions and policies

## What’s next

Based on our findings we’re committed to helping NHS app and NHS website teams implement our recommendations, with a particular focus on website-wide implementation of the new website guidance and integration pattern. We will also contribute to new app guidance for how web-based products should integrate with the app using a consistent, app-wide pattern.

Understanding the impact of the new app information architecture is key to the prioritisation of future work on NHS website pages that are included in app user journeys, so we will monitor the performance closely over the coming months.

## References

- [About the NHS.UK website](https://digital.nhs.uk/services/nhs.uk)
- [Integration pattern GitHub issue](https://github.com/nhsuk/nhsapp-frontend/issues/450)

[Read the original (including images!) on the NHS app design history site.](https://design-history.nhsapp.service.nhs.uk/navigation/2026/06/health-info-service-finding-experience/)
