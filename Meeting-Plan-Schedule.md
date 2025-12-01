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

