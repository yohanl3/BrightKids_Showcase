# BrightKids

**An educational Flutter application combining personalized storytelling with interactive learning about positive behavior.**

BrightKids is a group-developed mobile application that helps children explore everyday manners through themed stories, multiple-choice questions and encouraging feedback. It connects a Flutter interface with Firebase services and a Python/Flask backend integrating the OpenAI API.

## Implemented functionality

- **Account access:** email/password registration and sign-in using Firebase Authentication.
- **Profile and theme selection:** character selection and saved preferences, with Space, Forest and Magical learning environments.
- **Educational storytelling:** a story-generation integration that returns structured dialogue and an accompanying quiz, with themes and positive-behavior topics handled by the backend.
- **Interactive learning:** story progression, multiple-choice answer selection, correct/incorrect feedback and navigation to another story or theme.
- **Engaging presentation:** illustrated characters, animated backgrounds, video transitions and audio assets within the Flutter experience.

## Architecture

![BrightKids high-level architecture](architecture/overview.svg)

The Flutter application uses Firebase Authentication for account access and Cloud Firestore for profile and preference persistence. Its HTTP service layer connects to the Python/Flask story-and-quiz backend, which calls OpenAI Chat Completions. The backend also contains Firestore-backed progress functionality.

This diagram shows the components and integrations present in the reviewed implementation; it does not assert a currently running deployment.

| Area | Technologies |
| --- | --- |
| Mobile application | Flutter, Dart, Material widgets |
| Authentication and persistence | Firebase Authentication, Cloud Firestore |
| API integration | Dart HTTP client, JSON, Python, Flask |
| Story and quiz generation | OpenAI API |
| Multimedia interface | `video_player`, `audioplayers`, bundled visual assets |
| Prototyping and collaboration | Figma, Git, GitHub |

## My contributions

My contributions focused on **Flutter UI development** and **high-fidelity Figma prototyping**: designing the application's visual experience and contributing to its implementation within the group project.

The application, backend and visual experience were developed collaboratively. This showcase distinguishes my UI and prototyping work from the wider team's contributions and does not claim sole authorship of the application or its artwork.

## Implementation evidence and validation

Source inspection confirmed the Flutter screen flow, Firebase integration, HTTP/JSON request handling, story and quiz presentation, and answer-feedback navigation. The supplied Android emulator screenshots document the application's welcome, authentication, storytelling, quiz and feedback interfaces.

These are existing development captures. Preparing this showcase did not include a new build, an automated test run or a fresh end-to-end validation against live Firebase and OpenAI services. No automated test count or production-readiness claim is made.

## Application screenshots

Existing application captures are reproduced without altering the interface. They illustrate the development version and should not be treated as evidence of a new live story-generation request.

| Welcome | Authentication |
| :---: | :---: |
| <img src="screenshots/welcome.png" alt="BrightKids welcome screen with new and returning user options" width="280"> | <img src="screenshots/authentication.png" alt="BrightKids sign-in interface with empty email and password fields" width="280"> |

| Story interaction | Educational quiz | Positive feedback |
| :---: | :---: | :---: |
| <img src="screenshots/story.png" alt="Space-themed story dialogue about saying sorry" width="230"> | <img src="screenshots/quiz.png" alt="Multiple-choice educational quiz about apologizing" width="230"> | <img src="screenshots/feedback.png" alt="Encouraging feedback after a correct quiz answer" width="230"> |

## Project ownership

BrightKids was created as a collaborative SDGP group project. This repository is a portfolio showcase containing documentation and selected application visuals. It does not distribute the application source code, service credentials, private user data or standalone project artwork.

The screenshots include group-developed interfaces and embedded artwork. Public redistribution requires confirmation of contributor permissions and the applicable artwork and animation licenses; this showcase does not grant rights to those assets.
