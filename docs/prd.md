## Goal

Build a web based application for user practice and learn debate online.

## Target Audience

The target users of the system are children aged between 8 to 14, who are enthusiastic about debating. They can be either completely new to debating or experienced debaters.

## User Stories

### Account

- I can sign up/login to the system
- I can reset my password

### Debate

- I can schedule a debate with either a friend or with an AI.
- I can have a live debate with a friend or with an AI.
- I can search and view all my previous debates

### Network

- I can add/remove a user to/from my network as a friend
- I can chat with a friend in my network

## Functional Requirements

### Account

- When signing up, the user needs to provide a unique username, email and password.
- User uses the email and password to sign in.
- There is a "Forget password" link that user can click to initiate a password reset process. The app sends a link to the user's email, directing the user to a password reset process.

### Debate

- Users can schedule a debate with a friend by choosing a topic, date and time and duration.
- To debate with AI, there is no need to schedule one, users only need to decide the topic, the AI model, and date and time. The topic is a sentence with fewer than 100 characters.
- The duration can be 1 min, 5 minutes, 10 minutes, 30 minutes and 60 minutes.
- The AI model can be one of the following three: Kimi, Llama and Mistral.
- When scheduling a debate with a friend, an "Initiate Debate" button can be clicked to send the debate invitation to the opponent.
- Once a debate invitation is sent it is added to both debaters' pending debates.
- For a pending debate, a user can click and open it to see the details and choose to accept or decline it. If it is declined, it is added to both debaters' declined debates. If it is accepted, it is added to both debaters' scheduled debates.
- When starting a debate with an AI opponent, a "Start Debate" button can be clicked to start the date immediately.
- Users can click an "Enter" button of a scheduled debate at any time to enter the arena.
- If the user enters the arena before the scheduled time, the system notifies the user that the debate has not started yet.
- If the user enters the arena at or after the scheduled time, but before the scheduled end time, the arena shows the topic that is being debated, the two opponents and the time remaining are clearly shown.
- In a live debate, a debater can type in his/her argument in an input box and send it to the chat window above.
- A debate ends when the time is up, in which case, an AI judge is going to evaluate the arguments from both sides and notify the debater who won and why. Or when a debater decides to exit the debate, in which case the debater loses automatically.
- If the user does not enter the debate before the end time, the user loses the debate automatically.
- All debates that are ended are added to the user's debate history
- Each debate history is marked with the topic, the date and time, the opponent and whether it is a win, lost or tie.
- User can click each historical debate to see the full transcript, who won and the reason for winning.
- User can search historical debates by topic, opponent, date and time and winning status

### Network

- User can search any other users by their username.
- User can add another user to his/her network by sending an invitation.
- User can accept or decline a be-friend invitation
- User can start a chat window to chat with a friend in his/her network.

# 