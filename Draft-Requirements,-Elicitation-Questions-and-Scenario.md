# Draft Requirements
Build a system that aggregate information from different systems.

1. The system shall store references of contents from different resources.
2. When a user saves a content from any source, the system shall create a reference to the database.
3. When a user makes a saved content private, the system shall prevent other users to access it.
4. When a user saves a content to a public list, the system shall send notification to users that subscribed to it.
5. The system shall allow user to delete saved content.
6. The system shall allow user to edit saved content.
7. While edit mode is enabled, the system shall enable editing and deleting current posts.
8. The system shall allow user to take notes to a saved content.
9. When the saved content reference is deleted from its original source, the system shall list it as unavailable content.
10. The system shall check the original source at the end of the day to see if saved contents are still existing.
11. The system shall require user password at least 6 characters.

# Elicitation Questions
1. Do you store original data or keep a refence of content ? 
2. What is the most common device type for users ?
3. Can users without authentication access your contents ?
4. Is there an estimation for the total saved contents ?
5. Are you focusing on usage as a group or individual usage ?
6. How do you access content that are only available to limited users ?
7. Which authenticatoin method are you planning to use ?
8. How do users interact with each other after saving a content ?
9. Are you planning to place ads in the system ?
10. What is your estimated average active user count ?

# Scenario
### John the information collector: user scenario
John Doe works as a software developer for a long time. His job requires learning new technologies every day and because of this he researches many different sources quite frequently. He enjoys researching but he hates it when he loses one of the resource that he randomly saw on somewhere.

One day, one of friends recommended him bookmarking each website that he visits and grouping these bookmarks with appropriate naming. He really adopted the idea and created many bookmarks but when working together with his team, he realized that whenever he wants to share one of his bookmarks, he has to search for it on his enormous bookmark folders, find the correct source and the send it to his colleagues. He wants to use an application that he can share his sources with his team and make them reachable to anyone.

Also, he thinks that grouping bookmarks with an appropriate name gets quite hard when folders get bigger and bigger. He wants to label groups, search within them and also filter them.