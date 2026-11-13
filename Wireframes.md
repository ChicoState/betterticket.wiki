<img width="1600" height="1137" alt="login" src="https://github.com/user-attachments/assets/118b2392-bf54-4c1b-b50a-b169f0fafb14" />

Login frame

The entry point for everyone. Username and password fields, a Login button, a Forgot Password? link, and a Sign Up link for new users.

<img width="1600" height="1137" alt="forgotpwd" src="https://github.com/user-attachments/assets/aa9ee6d1-f738-4cf7-9b21-07d9f51d220f" />

Forgot Password frame

The user enters their email and presses Reset Password. Per the annotation on the frame, they are then redirected and told they will receive an email with reset instructions. After that they return to Login

<img width="1600" height="1137" alt="It ticket dashboard" src="https://github.com/user-attachments/assets/d304a4be-4557-45a0-ba5c-b6c714e0a4c8" />

Team Dashboard frame

The team's view of all tickets. A sidebar links to Tickets, Apps/tools, Messages, and Voice Channel, and a + button creates a new ticket. Each ticket card shows the client, a brief summary, a priority/status label (for example Urgent or Pending), and who it's assigned to (or Not Assigned).

Selecting a ticket opens Ticket Detail

<img width="1600" height="1137" alt="It team chat" src="https://github.com/user-attachments/assets/ce3f82c0-5f86-4e03-bf70-9737e6b31ad5" />

IT team internal chat frame

What it is: a shared chat for the support team, reached from Messages in the team dashboard sidebar. Staff use it to hand off tickets, ask each other for help, and share screenshots.
Layout: sidebar of channels and DMs, a feed with text and screenshot messages, and a message bar with Send.
Scenario: Alice gets stuck on Bob’s Blender install error, posts a screenshot in the chat, a teammate suggests a fix, and she takes it back to the ticket.

IT team tool/application frame

<img width="1600" height="1137" alt="IT tool page" src="https://github.com/user-attachments/assets/8efa9d1e-1c20-4c0c-a2fc-d2f59c86d581" />

What it is: a launchpad for the tools the support team uses to resolve tickets, so they don’t need a pile of bookmarks.
Layout: a 3x3 grid of cards, each with an icon or preview and a label (I made up examples like Remote Desktop, Password Reset, and Software Deployment).
Scenario: Alice opens it to push the Blender installer to Bob’s loaner laptop, then logs what she did on the ticket.


<img width="1600" height="1137" alt="It team chat with customer" src="https://github.com/user-attachments/assets/0224beda-998c-4086-8479-30448c65cbac" />

The customer’s message shows in blue on the left, and the team’s replies show in green on the right.
The team member types in the Reply box and uses the right panel to see what’s already been tried. They also leave notes for whoever picks the ticket up next.
If they need help, they use Add team member or go to the internal Team Chat (8), then come back and answer the customer.
The customer sees each reply, and the ticket status on their dashboard updates as the team works it.

<img width="1600" height="1137" alt="customerDashboard" src="https://github.com/user-attachments/assets/1c6150dd-47dc-4a78-b7e8-4e8a7f33bd16" />

Customer Dashboard frame

The customer's home base after logging in. It has:

Search for Issue bar at the top for looking up problems quickly.
Three shortcut cards: Ticket History, Request a Ticket, and Knowledge Base.
Recent Activity table showing description, ticket ID, created date, and status (Open, In Progress, or Closed) for their latest tickets.
A profile avatar in the top right.

<img width="1600" height="1137" alt="request" src="https://github.com/user-attachments/assets/e077ab00-943c-48f8-b3e7-db56ccc2bb35" />

Request a Ticket frame

A form with email, first name, last name, subject, and a free-text description, plus a Create Ticket button. Creating the ticket sends the customer back to the Customer Dashboard (3), where the new ticket shows up in Recent Activity with an Open status. It also appears on the Team Dashboard (6) for support staff.

<img width="1600" height="1137" alt="knowledgebase" src="https://github.com/user-attachments/assets/1216e4a3-6257-4139-8b9f-3774ec3b2d63" />

Knowledge Base frame

Self-service help articles, with a category filter (shown here as "Software and Installation"). The goal is that customers can fix common problems themselves before opening a ticket. If nothing helps, they go to Request a Ticket




