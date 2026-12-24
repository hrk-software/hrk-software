# Projects

AI and software that gets tested before it gets trusted. Each project runs on your own machine in a few minutes and shows how it was tested.

| | What it does | Proof |
| --- | --- | --- |
| **[ai-phone-receptionist](https://github.com/hrk-software/ai-phone-receptionist)** <br> Python, FastAPI, SQLite | Answers calls and books appointments, and checks what the AI says against the database first | First version caught 53 of 166 false booking claims. Rebuilt, it stopped 495 of 521 (95%) in an untouched public test set |
| **[live-auction](https://github.com/hrk-software/live-auction)** <br> Java, Spring Boot, PostgreSQL, React | Real-time car auctions that stay correct when many people bid at once | 0 broken rules with 16 threads on one car. Without locking: 19,709 |
| **[drone-route-planner](https://github.com/hrk-software/drone-route-planner)** <br> C++17 | Finds the fastest delivery flight a drone's battery can finish, with charging stops | Matches all 8,170 published benchmark routes it was tested on |
| **[ev-can-monitor](https://github.com/hrk-software/ev-can-monitor)** <br> Python | Finds faults in CAN bus data from any vehicle with a DBC file | Ran on 103 real car network definitions without a crash |

[![A model that lies to callers, with each false promise stopped](https://raw.githubusercontent.com/hrk-software/ai-phone-receptionist/main/docs/demo.gif)](https://github.com/hrk-software/ai-phone-receptionist)
