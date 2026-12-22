<img src="./sunset.gif" width="100%" alt="Madhav Khobare — Software Engineer and Startup Builder">

<p align="center">
  <a href="#selected-work"><b>Projects</b></a> &nbsp; ✦ &nbsp;
  <a href="#experience"><b>Experience</b></a> &nbsp; ✦ &nbsp;
  <a href="#toolkit"><b>Toolkit</b></a> &nbsp; ✦ &nbsp;
  <a href="https://www.linkedin.com/in/madhav-khobare/"><b>LinkedIn</b></a> &nbsp; ✦ &nbsp;
  <a href="mailto:madhavkhobare@gmail.com"><b>Email</b></a>
</p>

## Hi, I’m Madhav 👋

My first robot had one job. Stop before it hit a wall. I wired an ultrasonic sensor to an Arduino and wrote the C++ that turned an echo into a braking decision. Two years later, I was leading development of the apps that connect riders and drivers at **GatiGo Pink**.

<img src="./road.gif" width="100%" alt="My journey from an Arduino car in 2024 to a national hackathon win and a lead developer role in 2026">

I study **Information Technology at PCCOE, Pune** · Class of **2028** · **9.28/10 CGPA**. I ranked first in my department after my first year.

## Selected work

<a href="https://github.com/MadhavK3/niriksha"><img src="./niriksha.gif" width="100%" alt="Niriksha — three ESP32 nodes monitor six hazards. Signals travel from sensors through a gateway to a local alert."></a>

**What happens when the flood takes out the internet?** For [Niriksha](https://github.com/MadhavK3/niriksha), I linked three ESP32 nodes so warnings could still reach a local dashboard. Our team took the working prototype to IEEE INV.ENT 2026 and placed third.

<details>
<summary><b>Follow a reading through the system</b></summary>

```mermaid
flowchart LR
    A[Sensor node A] -->|Wireless mesh| G[ESP32 gateway]
    B[Sensor node B] -->|Wireless mesh| G
    G -->|MQTT| F[Local FastAPI service]
    F -->|WebSocket| D[React dashboard]
```

Water level alone can’t tell you whether floodwater is electrified. I used Kalman filtering to smooth noisy readings and combined water and voltage signals to flag potential danger. Keeping the alert path local meant the dashboard could still receive warnings during an internet outage.

[Explore the team repository](https://github.com/om29dev/niriksha)

</details>

<a href="https://github.com/MadhavK3/WeedSight-AI"><img src="./bench.gif" width="100%" alt="WeedSight AI CPU benchmark — 31.2 to 41.4 frames per second, a 32.7% throughput increase"></a>

**Could a smaller detector process more video on the same CPU?** I benchmarked seven [WeedSight AI](https://github.com/MadhavK3/WeedSight-AI) variants. The smallest used **65% fewer parameters** and processed **10.2 more frames per second**. At those rates, 1,000 frames take about 24 seconds instead of 32.

<a href="https://github.com/MadhavK3/civic_voice"><img src="./civic.gif" width="100%" alt="Civic Voice — a voice assistant for English, Hindi, Marathi and Tamil"></a>

**Can you apply for a government service by speaking your own language?** I co-developed [Civic Voice](https://github.com/MadhavK3/civic_voice), a Flutter app that helps people check scheme eligibility and draft a PAN application by voice. AWS Lambda connects the app to Amazon Bedrock.

## Experience

<img src="./night-ride.gif" width="100%" alt="A pink electric rickshaw travels through a pixel-art city at night. GatiGo Pink delivered GPS updates in under three seconds.">

**Lead Developer · GatiGo Pink** &nbsp; / &nbsp; Sep – Nov 2026  
I led development of the rider and driver apps and built the admin dashboard and website. Firebase and Google Cloud Functions delivered GPS updates in under three seconds.

**Software Engineering Intern · PCCOE R&D Cell** &nbsp; / &nbsp; May – Jul 2026  
For KrishiMitra, I connected a soil probe to FastAPI and streamed seven readings every five seconds. I built a Flutter app in 13 Indian languages that kept the latest sample available offline.

**AI Intern · My Job Grow × Techfest, IIT Bombay** &nbsp; / &nbsp; Jan – Mar 2025  
I built [Sports-AI](https://github.com/MadhavK3/Sports-AI), a React chatbot for four sports, with an Express API and MongoDB for conversation history.

## Toolkit

<img src="./tools.gif" width="100%" alt="Rotating skill globe with Flutter, React, TypeScript, Node.js, FastAPI, Firebase, Python, PyTorch, OpenCV, ESP32, Arduino and MQTT">

## Beyond the code

- **First place · Alphabyte 3.0** — I helped Team Hustlers shape the product idea and user flow during a 24-hour national hackathon.
- **AUD 750 grant · La Trobe University** — Our team secured funding for Civic Aegis, a flood and electrical safety project.
- **Campus leadership** — I serve as Co-Chair of IEEE ITSoc PCCOE and Head of Operations at the Microsoft Learn Student Chapter, where I coordinate workshops and hackathons.

<details>
<summary><b>✦ Unlock a bonus build</b></summary>

<img src="./engineering.gif" width="100%" alt="An animated circuit board with my initials on a floating chip">

My favorite design question is **what should still work when the network disappears?** For KrishiMitra, it was the farmer’s last soil reading. For Niriksha, it was the warning itself.

[Show me a problem you’re working on →](mailto:madhavkhobare@gmail.com?subject=Offline%20engineering)

</details>

---

**Building something that needs to work offline or run on a small device?**  
I’d love to hear about it. [Email me](mailto:madhavkhobare@gmail.com) · [Connect on LinkedIn](https://www.linkedin.com/in/madhav-khobare/)
