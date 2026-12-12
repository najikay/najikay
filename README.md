# Hi, I'm Naji

Computer Science student at the University of Haifa (B.Sc., graduating July 2027, then an M.Sc. at Haifa). I build **tools for AI agents** (Claude plugins and MCP servers used by tens of thousands of people) and work on **computer vision, SLAM and multi-agent LLM systems**.

## What I build

**Claude plugins & MCP** (80,000+ installs in the Claude plugin directory, December 2026)
- [Study Desk](https://github.com/najikay/claude-study-desk) - published in the Claude plugin directory, 40,000+ installs, 8,000+ monthly active accounts. Six study skills (flashcards with Anki export, quizzes, grading, explanations, revision plans, mock exams), every item tied to the material you give it; anything added from outside is labelled. Evals: 68/75 checks with the plugin vs 24/75 without.
- [Research Desk](https://github.com/najikay/claude-research-skills) - published in the Claude plugin directory, 40,000+ installs. Research skills for Claude: checking that citations are real, literature notes, paper comparison, related work, referee-style critique, decision matrices and a judged second opinion.
- [Research Desk checker](https://github.com/najikay/research-desk-checker) - the hosted MCP server behind Research Desk, also published as a standalone connector. It verifies a reference against five public scholarly indexes (Crossref, OpenAIRE, arXiv, Semantic Scholar, OpenAlex) and answers 60,000+ tool calls a month. Standard-library Python, stateless, with rate limits and per-service health counters.
- [Sim Lab](https://github.com/najikay/claude-simlab) - open source (installable from its own repo marketplace). A robotics simulation lab for Claude: swarms, formations, coverage and EKF cooperative localisation over lossy radio, plus a synthetic visual-odometry world scored by ATE/RPE, run as reproducible experiments through a 12-tool MCP server.
- More plugins: [Career Desk](https://github.com/najikay/claude-career-desk), [Writing Desk](https://github.com/najikay/claude-writing-desk), [Admin Desk](https://github.com/najikay/claude-admin-desk), [Decision Desk](https://github.com/najikay/claude-decision-desk). Each works only from the facts you give it and says what it could not verify.

**3D vision & SLAM**
- [visual-odometry](https://github.com/najikay/visual-odometry) - RGB-D visual odometry and sparse mapping from scratch: ORB tracking, depth-based EPnP + Gauss-Newton pose refinement, two-view keyframe triangulation, loop-closure detection. ATE 0.34 m on a TUM RGB-D sequence.
- [computer-vision-lab](https://github.com/najikay/computer-vision-lab) - four vision projects: metric reconstruction, Structure from Motion with COLMAP (PnP benchmarking, novel view synthesis), few-shot benchmarking of vision foundation models with a custom adapter, and differentiable 2D Gaussian Splatting with PCA initialization.

**Software engineering**
- [exam-management-system](https://github.com/najikay/exam-management-system) - full-stack exam-management platform (Java client-server): question bank, exam authoring, approval workflow, live exam delivery, grading, and reports. Led the three-person team - frozen wire contracts, per-PR review reports, CI. Built as our university semestral project.

**Multi-agent LLM systems**
- [research-paper-agents](https://github.com/najikay/research-paper-agents) - CrewAI agents that research a topic (biomimetic SLAM for drones) and emit a compiled IEEE LaTeX paper.
- [pursuit-cop-agent](https://github.com/najikay/pursuit-cop-agent) / [pursuit-thief-agent](https://github.com/najikay/pursuit-thief-agent) - autonomous game agents playing a distributed league over MCP against other teams, with commit-reveal integrity and audited, reproducible match reports. Our AI-orchestration final project.
- [graph-guided-debugger](https://github.com/najikay/graph-guided-debugger) - CrewAI agents that debug Python repos by navigating an AST knowledge graph, with a validation gate that blocks hallucinated fixes. 237 tests, ~96% coverage.
- [llm-debate-arena](https://github.com/najikay/llm-debate-arena) - a provider-agnostic three-agent debate framework with scoring, watchdogs, and cost tracking.

**Data science**
- [fraud-detection-ds](https://github.com/najikay/fraud-detection-ds) - reproduction and critical evaluation of a credit-card fraud detection model: found and fixed a data leak behind a "perfect" AUC, with a leak-free MLP baseline and feature-engineering ablation.

## Currently

- Final year of my B.Sc. (graduating July 2027), then an M.Sc. at the University of Haifa.
- Open to a part-time student position in the Haifa area.

email: najikayal4@gmail.com
