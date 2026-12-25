## Hi, I'm Akshit 

I'm a software engineering student at Deakin University in Melbourne, finishing in October 2027 and heading towards AI and ML engineering.

I like building something, load-testing it until it breaks, and working out why. My favourite projects are the ones where the numbers didn't say what I expected.

### Featured work

**[Smart Home Lighting System](https://github.com/Akshit307/smart_lighting)** · Node.js, AWS IoT Core, SQS, Lambda, DynamoDB<br>
A serverless IoT pipeline that controls lights from occupancy and flags lights left on in empty rooms. Under a 5,000-event burst, adding more Lambda capacity made the slowest messages *slower*. Digging through the logs showed the real cost was the number of messages at every step, so I fixed it by batching events at the edge. The slowest 1% of messages went from 4.7 s to 1.0 s, and at 10,000 events every event was delivered (the old path failed to send over 2,500).

**[Heart attack prediction: reproducing a published paper](https://github.com/Akshit307/mlhd)** · Python, scikit-learn, XGBoost<br>
A 2025 paper reported 98.5% accuracy. When I reproduced it, I found 723 of its 1,025 records were duplicates, so test patients were leaking into training. On unique patients the same method scores about 84.6%. I then built LACS, a leakage-aware stacking method that holds up under fair evaluation.

**[Robot Controller REST API](https://github.com/Akshit307/robot)** · C#, ASP.NET Core, PostgreSQL, EF Core<br>
A layered REST API with role-based authorisation, BCrypt/PBKDF2 password hashing, the repository pattern over ADO.NET and EF Core, and Swagger docs.

**[Sydney house price predictor](https://github.com/Akshit307/sydneyhousevaluepredictorsit307)** · Python, scikit-learn, Streamlit<br>
Price models trained on 97 sales I collected by hand across three very different suburbs, served through a Streamlit app.

### Team projects

**[Katabatic](https://github.com/datascience-works/Katabatic)** · Python, GitHub Actions, PyPI<br>
An open-source Python framework for synthetic tabular data. I lead the PyPI release and DevOps stream, and built a gated release pipeline in GitHub Actions that tests across three operating systems before anything is published.

**[Venture Pipeline Management System](https://github.com/InnovAIte-Deakin/Venture-Pipeline-Management-System)** · Next.js, Payload CMS, MongoDB, PostgreSQL, GitHub Actions<br>
An industry capstone with InnovAIte. I built the team's [CI pipeline](https://github.com/InnovAIte-Deakin/Venture-Pipeline-Management-System/blob/devops/add-ci-pipeline/.github/workflows/ci.yml) in GitHub Actions for the backend and frontend, then fixed around 30 bugs it surfaced, including a Next.js 14 to 15 migration and an exposed test route. I was Backend Co-Lead, then Documentation Lead, and presented our stream's work to the company owner.

### Tools I use

Python · scikit-learn · PyTorch · JavaScript / Node.js · C# / .NET · AWS · Docker · GitHub Actions · PostgreSQL · MongoDB

### Get in touch

[LinkedIn](https://www.linkedin.com/in/akshit-bhullar-850546423) · bhullarakshit@gmail.com
