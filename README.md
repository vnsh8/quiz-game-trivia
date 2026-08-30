# Trivia Showdown

A browser-based trivia quiz built with **HTML, CSS, and vanilla
JavaScript**.

Trivia Showdown presents a seven-question quiz in a polished
game-show-inspired interface. Players have 15 seconds to answer each
multiple-choice question, with live scoring, streak tracking, progress
feedback, answer explanations, and a final performance grade.

## Features

-   Seven-question trivia quiz
-   Four multiple-choice options per question
-   15-second timer for each question
-   Automatic submission when the timer reaches zero
-   Live score tracking
-   Correct-answer streak tracking
-   Question progress indicator
-   Visual feedback for correct and incorrect answers
-   Explanations for every question
-   Final score and percentage
-   Performance grading system
-   Complete round recap
-   Restart functionality
-   Responsive layout for smaller screens
-   Reduced-motion support through `prefers-reduced-motion`

## How to Play

1.  Select **Start the show**.
2.  Read the question and choose one of the four available answers.
3.  Answer before the 15-second timer expires.
4.  Review the feedback and explanation.
5.  Select **Next question** to continue.
6.  After the seventh question, view your final score and grade.
7.  Select **Take the stage again** to start a new quiz.

If the timer reaches zero before an answer is selected, the question is
counted as incorrect.

## Quiz Structure

The quiz contains seven questions covering general knowledge topics
including:

-   Astronomy
-   Geography
-   Literature
-   Chemistry
-   Geography and oceans
-   Computing
-   Chemistry and elements

Each question contains four possible answers, one correct answer, and an
explanation displayed after the question is answered.

## Scoring

Each correct answer increases the player's score by one point.

The quiz also maintains a current correct-answer streak:

-   A correct answer increases the streak by 1.
-   An incorrect answer or unanswered question resets the streak to 0.

The final result is calculated from the number of correct answers out of
seven.

### Grade System

    Score Percentage  Grade  Verdict
  ------------------ ------- ----------------------------
                100%    S    Perfect run. House record.
             80--99%    A    Trivia legend.
             60--79%    B    Solid showing out there.
             40--59%    C    Getting there. Study up.
           Below 40%    D    Back to the green room.

## Timer

Each question has a **15-second time limit**.

The timer is represented by both:

-   A visual progress bar
-   A numerical countdown

When five seconds or less remain, the timer changes to a warning state.
When the timer reaches zero, the question is automatically submitted as
unanswered.

## Answer Feedback

After an answer is submitted:

-   The correct option is highlighted.
-   An incorrect selected option is highlighted separately.
-   Other options are visually faded.
-   The score is updated.
-   The streak is updated.
-   A verdict is displayed.
-   An explanation for the correct answer is shown.

The answer buttons are disabled after submission to prevent multiple
answers for the same question.

## Final Results

After all seven questions are completed, the quiz displays:

-   Final grade
-   Number of correct answers
-   Performance verdict
-   Question-by-question recap
-   Selected answer
-   Correct answer when the player's response was incorrect

The recap provides a complete review of the current quiz attempt.

## Design

The interface follows a theatrical game-show aesthetic with:

-   Dark red curtain-inspired backgrounds
-   Gold accent colors
-   Marquee-style animated bulbs
-   Serif display typography
-   Clean interface typography
-   Progress and timer indicators
-   Card-based question layout
-   Distinct visual states for correct and incorrect answers

The project uses **Playfair Display**, **Inter**, and **Space Mono**
fonts from Google Fonts.

## Technologies

-   HTML5
-   CSS3
-   Vanilla JavaScript
-   Google Fonts

No frameworks, build tools, or external JavaScript libraries are
required.

## Project Structure

``` text
.
├── trivia-quiz.html
└── README.md
```

The complete quiz application is contained in `trivia-quiz.html`,
including its HTML structure, CSS styling, question data, timer logic,
scoring system, and result handling.

## Running Locally

No installation or build process is required.

### Directly in a Browser

Clone or download the repository and open:

``` text
trivia-quiz.html
```

in any modern web browser.

### Using a Local Server

From the project directory, run:

``` bash
python -m http.server
```

Then open the local address provided by the server in your browser.

## Browser Compatibility

The project is intended for modern browsers supporting standard HTML5,
CSS3, and JavaScript functionality.

## Possible Future Improvements

-   Randomized question order
-   Question categories and difficulty levels
-   Larger question database
-   Persistent high scores using `localStorage`
-   Multiple quiz modes
-   Best-of-time or speed-based scoring
-   Sound effects
-   Leaderboards
-   Custom quiz creation
-   Online multiplayer functionality

## License

No license is currently specified for this project. If the repository
will be publicly distributed or reused by others, an appropriate
open-source license should be added.

------------------------------------------------------------------------

A lightweight trivia game implemented with HTML, CSS, and JavaScript.
