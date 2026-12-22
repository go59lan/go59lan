# Hi, I'm Golan Katzav

Computer Science student at HIT (Dean's List, GPA 98) with a background in QA automation. I build Python test automation, hardware integrations and security tooling.

- **QA Automation Engineer at Akamai** (Aug 2022 – Jun 2024): Python/pytest test suites and frameworks for cybersecurity products, nightly test labs across large server fleets, CI/CD
- **Robotics & Computer Lab Assistant at HIT**: embedded and computer-vision systems on Raspberry Pi and Arduino
- **F-35 Avionics Technician**, Israeli Air Force
- Graduate of **Magshimim**, Israel's national cyber excellence program

Open to student and junior roles in QA automation, embedded software and cybersecurity.

## Open source

Two bug fixes merged into the core [Julia](https://github.com/JuliaLang/julia) language, each with regression tests:

- [**#65023**](https://github.com/JuliaLang/julia/pull/65023) TOML: decode `\xHH` escapes as Unicode code points. The TOML parser produced invalid UTF-8 for non-ASCII hex escapes. The fix adds a backward-compatible option to `Base.unescape_string`, and two previously failing toml-test conformance cases now pass.
- [**#64678**](https://github.com/JuliaLang/julia/pull/64678) Fix `showerror` for truncated SubStrings. Reporting a string-index error on a SubString that starts mid-character threw a second error. Verified against the full strings test suite (2.68M passing tests).

## Projects

| Project | What it does | Stack |
|---|---|---|
| [**Robotic Hand Learning Platform**](https://github.com/go59lan/robotic_hand_helper) | Hebrew voice tutor for children that shows every number on a five-finger robotic hand. Layered platform with a PC-to-Arduino serial protocol (handshake, OK/ERR acks), hardware check scripts and a simulation mode that runs without the hand. | Python, C++ (Arduino), Gemini Live API, WebSockets |
| [**Gmail Threat Analyzer**](https://github.com/go59lan/MaliciousEmailScorer) | Gmail add-on with a FastAPI backend that flags phishing, BEC, typosquatting, spoofed links, hidden VBA macros and HTML smuggling, checks URLs against URLhaus threat intel and rates each email by its worst finding. | Python, FastAPI, Google Apps Script |
| [**CheckHit**](https://github.com/ELAD1010/checkhit-server) *(team project)* | AI grading platform for HIT, integrated with Moodle via LTI 1.3. I worked on the backend, the Gemini grading integration and the AWS deployment. | TypeScript, Node.js, PostgreSQL, Docker, AWS |

## Tools I work with

Python · pytest · C · C++ · TypeScript · Linux · Git · CI/CD · Docker · AWS · Arduino · Raspberry Pi · Claude Code

## Contact

[LinkedIn](https://www.linkedin.com/in/golan-katzav-9520051b8)
