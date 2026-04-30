Sequence Diagram for Hot Wars:




<img width="1192" height="833" alt="image" src="https://github.com/user-attachments/assets/26fa074a-ed15-44b1-a1e6-3647129c2610" />
This sequence diagram is for how data is received from the database and displayed on the UI. This process starts with the user picking the trivia option or the valorant option. Once the user pick an option, the frontend (Play.jsx) sends a fetch request to the backend (database.jx) for the data set based on the user's choice. The backend receives the request, and connects to the MongoDB database and runs a query. MongoDB return the result of the query back to the backend. And then backsend sends that data to the frontend and then frontend displays data on to the UI.

Creator: Gurdeep Singh
Verified by: 