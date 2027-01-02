<img src="./assets/camera.svg" alt="Bhupathiraju Harshith Varma, Computer Science &amp; Engineering student, Amrita Vishwa Vidyapeetham. A security camera drawn in text spots a visitor walking in and says: it is you, hello!" width="100%">

## You just walked in

I'm a Computer Science student at Amrita Vishwa Vidyapeetham, and I like building software people can use. Then I go looking for where it breaks: on real chats, on a library of 5 million articles, on photos the model has never seen. Right now I'm building InventCite with my team.

**[LinkedIn](https://www.linkedin.com/in/harshith-varma-bh)** &nbsp;·&nbsp; **[Email](mailto:bhharshithvarma@gmail.com)** &nbsp;·&nbsp; **[Try Colophon](https://colophonreader.app)**

## Main footage

### 📖 [Colophon](https://github.com/harshith121247/Colophon-RSS)

New articles from the websites you follow, on one calm page that has an end. It's free, has no ads and works offline. I simulated 25,000 feeds for 24 hours and it didn't miss a single deadline. With 300 people reading at once, 95% of answers came back within 40 ms.

<sub>Built with TypeScript, Next.js, Fastify, PostgreSQL, Redis</sub>

### 🎓 [StudyBaton](https://github.com/harshith121247/StudyBaton)

When ChatGPT's free limit cuts off a study session, this Chrome extension carries the chat over to Claude or Gemini. It keeps code, tables and maths readable, and warns you when it couldn't read something. I used it in five real study sessions and wrote down every problem they showed.

<sub>Built with plain JavaScript, no outside libraries, no server</sub>

### 📷 [SourceCam Forensics](https://github.com/harshith121247/SourceCam_Forensics)

Works out which phone took a photo from the traces its camera leaves behind. It got 600 of 680 unseen photos right (88.2%), and 73 of the 80 mistakes were between two phones of the same model. Built in a team of three.

<sub>Built with PyTorch, ResNet-18, OpenCV, Streamlit</sub>

## Bugs caught on camera

Four bugs from building these, and what was actually causing them.

| Spotted in | What it looked like | What was really happening |
| :--- | :--- | :--- |
| **SourceCam** | 100% right in training, 51% on new photos | Shrinking and smoothing the photos wiped out the sensor noise the model needed. Full-size crops took it to 88%. |
| **StudyBaton** | 14 of 16 answers missing on a test page | ChatGPT adds an empty box first and writes the answer into it a moment later. |
| **StudyBaton** | A short chat ended with messages from a different chat | ChatGPT swaps chats without loading a new page, so the old messages were still there. |
| **Colophon** | An 80 ms database query took 2 seconds longer | PostgreSQL was compiling the query to machine code before running it. |

## Also on the tape

| Project | What it does |
| :--- | :--- |
| **InventCite** | Describe an invention and it compares each part with existing patents and papers. I worked on search, ranking, claim charts and the claim-writing assistant (team project, private for now) |
| **[Smart Home Security](https://github.com/harshith121247/smartHome)** | The real version of the camera above: draw a zone and get a Telegram photo when a person enters it |
| **[DRIFT-SENSE](https://github.com/Mannava-Daasaradhi/DRIFT-SENSE)** | Finds one spot on a chip where every spot looks the same. I trained the optional re-ranking model and wrote the failure analysis (hackathon, team project) |
| **[BookRevive](https://github.com/harshith121247/bookrevive)** | Gives a flat PDF a clickable outline, highlighted headings and a linked cheat sheet |
| **[CampusPool](https://github.com/harshith121247/campuspool)** | Ride-sharing for Amrita Coimbatore students, where phone numbers stay hidden until the host accepts |
| **[Opportunities](https://github.com/harshith121247/Opportunities)** | A campus board where students and faculty post projects, internships and research |

## Equipment

| Area | Tools |
| :--- | :--- |
| Languages | Python, TypeScript, JavaScript, Java, C, SQL |
| AI and vision | PyTorch, YOLOv8, OpenCV, scikit-learn |
| Web | Next.js, React, Fastify, FastAPI, Flask |
| Data | PostgreSQL, Redis, MongoDB, Docker |
