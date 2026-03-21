## Goal

Build a web based application named "DebateMaster" for users to practice and learn debate online.

## Target Audience

Children aged between 8 to 14, who are enthusiastic about debating. 

## User Stories

### Account

- As a user, I can sign up/login to the system

### Debate

- As a user, I can a practice debate with an AI model.
- As a user, I can view all my previous debates.

## Functional Requirements

### Account

- When signing up, the user needs to provide a unique user name, email and password.
- Once signed up , user uses email and password to sign in.

### Debate

* Once  signed in, the app greets the user with a dashboard that shows some stats of the user's performance, a way to start a debate with AI, and some of the latest debate history.
- To start a debate with AI, users need to type in the topic, select the AI model, and duration. 
- The duration can be 1 min, 5 minutes, 10 minutes, 30 minutes or 60  minutes.
- The AI model can be Kimi, Llama or Mistral.
- A "Start Debate" button can be clicked to enter the arena and start the debate immediately.
- In the arena, the topic, two opponents and the time remaining are clearly shown.
- In the arena, a debater can type in his/her argument in an input box and send it to a chat window where the AI's counter argument will also appear.
- A debate ends when the time is up, in which case, an AI judge is going to evaluate the arguments from both sides and decides the winner and why. Or if the user decides to exit the debate, in which case the he/she loses automatically. 
- All ended debates that are added to the user's debate history list
- Each debate history in the list is marked with the topic, the date and time, the opponent and whether it is a win, lost or tie.
- User can click each historical debate to open up an modal to see the full transcript and an in-depth analysis. He/she can also down the transcript as a PDF file.
- User can search historical debates by topic, opponent, date and time and winning status

## Tech Stack

* Next.js

* React

* Tailwind CSS 
