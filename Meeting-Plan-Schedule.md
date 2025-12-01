# 📆 Meeting Plan Schedule (January–April 2025)

## ✅ Phase 1: Development, Testing & Validation (January–April 2025)

| **Week** | **Dates**      | **Meeting Focus**                                                              | **Participants**                  | **Details / Deliverables**                                                |
|----------|----------------|---------------------------------------------------------------------------------|-----------------------------------|---------------------------------------------------------------------------|
| Week 1   | Jan 6–12       | Kickoff & Final Task Assignment                                                | All Team                          | Review PRD, assign UI/ML/backend tasks. Discuss GitHub branching.        |
| Week 2   | Jan 13–19      | UI Development Progress + Data Collection Setup                                | UI Team, ML Team                  | Start iOS screen implementation. Begin collecting digital board screenshots.|
| Week 3   | Jan 20–26      | ML Labeling + Dataset Architecture (Digital Boards)                            | ML Team                           | Finalize YOLOv11s labels. Discuss Roboflow strategies.                    |
| Week 4   | Jan 27–Feb 2   | Preprocessing Pipeline Testing – Chessboard Cropping Tool                      | ML Team, Backend                  | Run `ChessboardDetector`, generate 800x800 crops. Validate on real data.  |
| Week 5   | Feb 3–9        | TA Validation Meeting Prep – UI + Early YOLO Model Output                      | All Team                          | Align on milestones and show early detection results on chess.com/lichess boards.|
| Week 6   | Feb 10–16      | 📌 **TA Meeting (Validation)** + Reflection                                     | All Team                          | Collect TA feedback, update wiki. Improve backend and ML model paths.     |
| Week 7   | Feb 17–23      | Model Refinement + UI Integration Discussions                                  | ML + UI + Backend                 | Improve Roboflow results. Discuss inference routing and frontend preview. |
| Week 8   | Feb 24–Mar 2   | Live FEN Parsing Integration + Backend Testing Pipeline                        | ML + Backend + iOS                | Test Stockfish API bridge. Validate FEN output against detection results. |
| Week 9   | Mar 3–9        | Testing UI + Piece Detection Mockup on App                                     | UI + ML                           | Evaluate frontend integration with test outputs (demo overlays).          |
| Week 10  | Mar 10–16      | 📸 Generate Missing Endgame & Puzzle Boards                                     | ML Team                           | Add pawnless boards and uncommon FENs to training set.                    |
| Week 11  | Mar 17–23      | Backend Integration Sprint – Stockfish + FEN Routing                           | Backend + iOS                     | Test full flow: image ➝ YOLO ➝ FEN ➝ API ➝ Suggested Move.               |
| Week 12  | Mar 24–30      | Test Automation Plan + UI Polish                                               | QA + UI                           | Design test cases, usability testing. Polish AR overlay usability.        |
| Week 13  | Mar 31–Apr 6   | 📊 Presentation & Slideshow Review                                              | All Team                          | Finalize slides, script, and video demo for presentation.                 |
| Week 14  | Apr 7–13       | 📢 **Presentation Week**                                                        | All Team                          | First-phase capstone presentation.                                        |
| Week 15  | Apr 14–20      | Feedback Processing + Wiki Documentation Update                                | All Team                          | Add architecture diagrams, FEN validation explanation to wiki.            |

<html>
<head>

</head>
<body>


<p class="p2"><span class="s2"><h3><b>✅ Phase 2: Real-Time AR Development (September–December 2025)</b></h3></span></p>



Week | Dates | Meeting Focus | Participants | Details / Deliverables
-- | -- | -- | -- | --
Week 1 | Sept 2–8 | 📸 Live Camera Feed Setup | UI Team, ML Team | Set up AVCaptureSession in Swift. Ensure smooth live feed rendering and prepare for cropping logic.
Week 2 | Sept 9–15 | 🟩 Board Alignment Overlay (AR UI) | UI Team | Add 800×800 square overlay to help user align board. Tweak layout for Chess.com and Lichess themes.
Week 3 | Sept 16–22 | 🔁 Roboflow API Integration | UI Team, ML Team | Connect live video feed to Roboflow’s hosted model. Send frames at 1.5s interval and log latency metrics.
Week 4 | Sept 23–29 | 🧠 Mapping to FEN | ML Team | Convert YOLO detections into 64-square FEN using coordinate mapping logic. Validate on test positions.
Week 5 | Sept 30–Oct 6 | ♟️ Stockfish Integration | ML Team, Backend | Send FENs to Stockfish API and retrieve best move. Display suggestion in console or debug overlay.
Week 6 | Oct 7–13 | 🧪 Real-Time Testing on Devices | UI Team, ML Team | Test full pipeline on iPhones. Debug alignment issues. Add user error messages (e.g., “No board detected”).
Week 7 | Oct 14–20 | 🖼️ Visual Feedback Overlay | UI Team | Overlay suggested move (e.g., arrow or highlight) on camera feed. Improve UX clarity.
Week 8 | Oct 21–27 | 🧩 Manual Capture Mode + Refactoring | UI Team, Backend | Add optional button to freeze frame and analyze. Refactor pipeline, handle edge cases.
Week 9 | Oct 28–Nov 3 | ✅ Release Candidate Pipeline Stabilization | All Team | Finalize AR pipeline. Test detection consistency across different themes and device models.
Week 10 | Nov 4–10 | 🧪 QA Sprint – Bugs, Crashes, Accuracy Logs | QA Team, ML Team | Run checklist-based QA on app. Log detection accuracy, latency, and UI responsiveness.
Week 11 | Nov 11–17 | 🎬 Presentation Prep + Visual Demo Material | All Team | Record demos showing full flow. Create visual overlays for showcasing move prediction & FEN generation.
Week 12 | Nov 18–24 | 📝 Final Code Freeze + Internal Documentation | All Team | Finalize all scripts, endpoint logic, and internal developer documentation for final delivery.
Week 13 | Nov 25–Dec 1 | 🎤 Final Presentation + Feedback Incorporation | All Team | Deliver final capstone pitch. Collect and integrate feedback into repo or documentation if needed.




</body>
</html>