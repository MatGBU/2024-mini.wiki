# Summary of decisions
Due to the relatively small nature of the project, there were not many decisions to make. 
However, here are the main ones that affected the end product:

1. Using Firestore
2. Using Realtime DBs (vs Firestore DBs)

***

# Rationale 

1. It is a free, easy to use service that handles both databases and webpages. As such, we realized that it would fulfill all the requirements set forth by the project (without having to use more than 1 service). Furthermore, it also has integrated SDKs and thorough documentation, hence it would allow for an easy development experience.

2. While Firestore DBs are far more versatile than Realtime DBs---with the former being an organized collection of docs and the latter just being a single JSON tree---the data model required for this project was relatively simple, as we were only organizing by users and game IDs. Thus, Realtime DBs were chosen as a way to make the process easier and avoid dealing with feature bloat (because we have no plans to scale/provide offline data access/run a low latency app).
