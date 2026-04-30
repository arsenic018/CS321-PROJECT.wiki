## Sequence Diagram #1:

<img width="1192" height="833" alt="image" src="https://github.com/user-attachments/assets/26fa074a-ed15-44b1-a1e6-3647129c2610" />
This sequence diagram is for how data is received from the database and displayed on the UI. This process starts with the user picking the trivia option or the valorant option. Once the user pick an option, the frontend (Play.jsx) sends a fetch request to the backend (database.jx) for the data set based on the user's choice. The backend receives the request, and connects to the MongoDB database and runs a query. MongoDB return the result of the query back to the backend. And then backsend sends that data to the frontend and then frontend displays data on to the UI.

Creator: Gurdeep Singh

Verified by: Joseph Jung


## Model View Controller Diagram for Game Logic:

<img width="900" height="900" alt="image" src="https://github.com/user-attachments/assets/d91ca49a-c942-467a-b72a-92de8c0c838e" />

This diagram breaks down the game logic and how it connects to the frontend display. The model represents the game state, which keeps track of the necessary variables such as score, health, and the questions falling while the game is running. The View represents the game's user interface. The controller communicates between the model and view and handles the underlying game logic loop. 

Creator: Joseph Jung

Verified by:Gurdeep Singh

## Sequence Diagram #2:

<img width="1200" height="1000" alt="image" src="https://github.com/user-attachments/assets/57cb4814-4a0f-4933-bbfa-4b1954c50e3f" />

This sequence diagrams goes over the overarching layers as well interactions with the player. You will see in this sequence diagram how our different layers (Player - UI - Backend - Database) communicate. 

Creator: Joseph Jung

Verified by: Satjeev Radhakrishnan

<img width="1843" height="1152" alt="Hotwars Layer Diagram" src="https://github.com/user-attachments/assets/f86e4216-567f-4a0b-bbf4-f757b2a2d68c" />


Creator: Aryan Patel

Verified by: Joseph Jung

<img width="1843" height="1152" alt="UI Layer Diagram" src="https://github.com/user-attachments/assets/64946531-6fb2-418a-a9e1-d191626aa803" />


Creator: Aryan Patel

Verified by: Gurdeep Singh

<img width="1843" height="1152" alt="Hotwars Layer Diagram" src="https://github.com/user-attachments/assets/98e060a1-70fa-4ecd-8f1a-fd57bf76fea7" />


Creator: Aryan Patel

Verified by: Joseph Jung


