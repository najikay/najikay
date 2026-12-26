# Hi, I'm Naji

Computer Science student at the University of Haifa (B.Sc., graduating July 2027, then an M.Sc.). I build **tools for AI agents** (Claude plugins and a hosted MCP server) and work on **computer vision, SLAM and multi-agent LLM systems**.

## What I build

**Claude plugins & MCP** (100,000+ installs in the Claude plugin directory, December 2026)
- [Study Desk](https://github.com/najikay/claude-study-desk) - published in the Claude plugin directory, 50,000+ installs. Six study skills (flashcards with Anki export, quizzes, grading, explanations, revision plans, mock exams), built to work from the material you give it and to label anything added from outside. Eval results, misses included, are in the repo.
- [Research Desk](https://github.com/najikay/claude-research-skills) - published in the Claude plugin directory, 50,000+ installs. Research skills for Claude: checking that citations are real, literature notes, paper comparison, related work, referee-style critique, decision matrices and a judged second opinion.
- [Research Desk checker](https://github.com/najikay/research-desk-checker) - the hosted MCP server behind Research Desk, also published as a standalone connector. It verifies a reference against five public scholarly indexes (Crossref, OpenAIRE, arXiv, Semantic Scholar, OpenAlex) and answers 10,000+ tool calls a day. Standard-library Python, stateless, with rate limits and per-service health counters.
- [Sim Lab](https://github.com/najikay/claude-simlab) - open source (installable from its own repo marketplace). A robotics simulation lab for Claude: swarms, formations, coverage and EKF cooperative localisation over lossy radio, plus a synthetic visual-odometry world scored by ATE/RPE, run as reproducible experiments through a local MCP server.
- More plugins: [Career Desk](https://github.com/najikay/claude-career-desk), [Writing Desk](https://github.com/najikay/claude-writing-desk), [Admin Desk](https://github.com/najikay/claude-admin-desk), [Decision Desk](https://github.com/najikay/claude-decision-desk). Each is written to work from the facts you give it and to say what it could not verify.

## University projects

**3D vision & SLAM**
- [visual-odometry](https://github.com/najikay/visual-odometry) - RGB-D visual odometry with sparse mapping, in Python with OpenCV and NumPy: ORB tracking, EPnP + RANSAC with my own Gauss-Newton refinement, and keyframe triangulation. Trajectory error (ATE) of 0.32 m over the 18.8 m TUM RGB-D sequence it was tuned on, and 0.49 m and 1.28 m on two robot sequences it was not tuned on. It detects loops but does not correct for them yet.
- [computer-vision-lab](https://github.com/najikay/computer-vision-lab) - three course notebooks: Structure from Motion with COLMAP (camera localization, novel view synthesis), few-shot classification on frozen foundation-model features with a small trained adapter, and a differentiable 2D Gaussian splatting renderer.

**Software engineering**
- [exam-management-system](https://github.com/najikay/exam-management-system) - a Java client-server exam platform (JavaFX, MySQL): question bank, exam building and approval, timed exams, grading and reports. Three-person semester project; I led the team.

**Multi-agent LLM systems** (course projects with a partner)
- [pursuit-cop-agent](https://github.com/najikay/pursuit-cop-agent) / [pursuit-thief-agent](https://github.com/najikay/pursuit-thief-agent) - agents that play a cops-and-thieves game over MCP against other teams' agents. Both sides commit to their moves with hashes, so each match can be checked afterwards.
- [research-paper-agents](https://github.com/najikay/research-paper-agents) - a CrewAI + LangGraph pipeline that takes a topic and drafts an IEEE-style paper in LaTeX, compiled to PDF. An experiment in agent orchestration; the generated text is a draft, not reviewed research.
- [graph-guided-debugger](https://github.com/najikay/graph-guided-debugger) - a prototype that uses a graph of a Python file's structure to show an LLM only the code near a bug. Demonstrated on one small, known bug.
- [llm-debate-arena](https://github.com/najikay/llm-debate-arena) - two LLM agents debate a topic and a third judges, with live streaming and cost tracking. Works with several model providers.

**Data science**
- [fraud-detection-ds](https://github.com/najikay/fraud-detection-ds) - a re-check of a credit-card fraud tutorial that reported a perfect AUC. The score came from a data leak; the project fixes it and reports the results without it.

## Currently

- Final year of my B.Sc. (graduating July 2027), then an M.Sc.
- Open to a part-time student position in the Haifa area.

email: najikayal4@gmail.com
