## French Conjugation Coach
https://french-conjugation-coach.vercel.app/

## Overview
French Conjugation Coach is a web application I developed to make practising French verb conjugations more accessible and engaging. I originally created it to address a problem I had encountered in French learning: practising conjugations can become repetitive, unrewarding and it can be difficult to identify areas that need improvement.

The application provides an interactive environment where students can practise their conjugations, monitor their progress and develop confidence in using different French tenses. It adds motivation to practise through live leaderboards in each class set up by a teacher. At a local school, approximately 100 students used the platform with the final result being succesful in most of its goals.

## Technologies Used
• Next.js and React: Used to create a modern, engaging user interface. It provides visual feedback such as feedback on students' answers as they work through verbs, and allows users to navigate through the various pages: the home page, verb practise page, classes page, settings and help page. It also provides a layout that adapts to both mobile and computer screens
• Typescript and Javascript: Used to calculate feedback data for students and teachers to see how well different verbs and tenses are being conjugated, as well as manage the leaderboards and generate verb conjugation questions.
• Supabase: Used for managing the 3NF database, user authentication and creating live leaderboards.
the signup page
Goals and Purpose
The primary goal was to create a more engaging way for students to practise French conjugations, while making it easier to identify weaknesses and track improvement. Users can see their improvement through various tracked statistics such as tense accuracies, their points and their daily streak encouraging them to continue practicing.

Alongside the educational purpose, I wanted to explore how a relatively complex linguistic system could be represented efficiently in software. French verbs follow recurring conjugation patterns, meaning that many verbs share the same rules, while others introduce specific irregularities.

Rather than manually storing every conjugated form of every verb, I researched these patterns and designed a more efficient database structure. Verbs could be assigned to conjugation groups, allowing the application to generate their regular forms from shared rules and store only the exceptions for irregular verbs. This reduced unnecessary duplication by at least an estimated 80% and made the system easier to maintain and extend.


## Features
The application provides an interactive environment for students to practise French verb conjugations, with their performance recorded to help them monitor their progress. Accuracy is tracked across individual tenses, allowing students to identify specific areas where they may need further practice.

Students can also join classes, making it easier to organise practice within a school environment, and compete on leaderboards which introduce a competitive element to encourage more regular engagement.

Behind the practice system, conjugations are generated using shared grammatical patterns, with individual exceptions accounted for where necessary. This allows the application to support a wide range of French verbs without needing to store every conjugated form separately.

## Conclusion
Developing the French Conjugation Coach gave me the opportunity to apply software engineering to a practical problem and create something that benefited other students. Seeing approximately 100 students use the application, alongside a 35% increase in average practice time, demonstrated the potential impact of the project.

One of the most valuable aspects of the development process was designing the conjugation system. Researching the underlying linguistic patterns and translating them into an efficient data model challenged me to think beyond simply making the application work, and instead consider how to make its underlying structure scalable and maintainable.

Overall, the project strengthened my experience in full-stack development while reinforcing my interest in breaking down complex problems and designing effective computational solutions.
