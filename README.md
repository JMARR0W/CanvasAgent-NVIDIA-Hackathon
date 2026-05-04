# CanvasAgent-NVIDIA-Hackathon
A NemoClaw agent for canvas that releases newsletter style feedback on submitted assignments.

Personal Grading Feedback Agent:
An autonomous agent that polls Canvas every hour for newly graded assignments. On detection, it fetches the submission, rubric, and assignment grade, then generates specific, cumulative feedback by retrieving patterns from the user's past submissions in the same course. Patterns are extracted incrementally: each new grade updates a running model of recurring weaknesses (e.g., "syntax errors," "combinational counting problems," "direct proof clarity"). If any grades are incorrect on Gradescope, automatically requests a regrade with the reasoning why.

Demo scope: CSE 16 homework submissions, with one quarter of pre-seeded real submission history.

Persistent memory: SQLite for submission records and extracted patterns, retrieved via course + pattern tags when generating new feedback.

Surface: Telegram bot pushes feedback within 60 seconds of grade detection.

Deployed on Brev.dev, sandboxed by NemoClaw with scoped Canvas access: the agent can read submissions and file regrade requests, but cannot alter submissions or delete coursework. OpenShell enforces these boundaries at the kernel level.
