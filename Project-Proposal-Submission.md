# ChessMentor Wiki

## Team Members and Their Roles
| Name               | Role                     | Email             |
|--------------------|--------------------------|-------------------|
| Mohamed-Obay Alshaer | ML Engineer            | malsh094@uottawa.ca |
| Sam Touahri        | ML Engineer              | otoua046@uottawa.ca |
| Justin Bushfield   | iOS Developer            | jbush023@uottawa.ca |
| Samuel Rose        | QA Specialist            | srose096@uottawa.ca |
| Anas Hammou        | iOS Developer            | ahamm073@uottawa.ca |

## Customer Information
| Name          | Affiliation    | Email              |
|---------------|----------------|--------------------|
| Omar Al-Dib   | CUSmile (Charity) | Mromaldib@gmail.com |

## Objectives
### Benefits to the Customer
- Enhance chess gameplay with real-time AR analysis.
- Improve decision-making with intelligent move suggestions.
- Provide an accessible and user-friendly chess tool for all skill levels.

### Key Goals
- Develop a robust iOS application for chessboard detection and analysis.
- Seamlessly integrate AR and ML technologies for real-time gameplay insights.
- Ensure offline functionality and accessibility for users.
- Potentially transition into developing an app for Apple Vision Pro that will allow users to train against the StockFish algorithm 

### Criteria for Success
- Achieve >95% accuracy in chessboard detection.
- Maintain a move suggestion latency of <1 second.

## Expected/Anticipated Architecture
1. **Chessboard Detection**
   - Framework: OpenCV (via Swift or Objective-C bridging).
   - Input: Static image or live camera feed.
   - Output: Cropped, aligned 8x8 chessboard image.

2. **Piece Recognition**
   - Framework: CoreML.
   - Model: Fine-tuned Yolo for classifying chessboard squares.
   - Input: Individual square images.
   - Output: Class labels (e.g., empty, white_pawn, black_queen).

3. **Move Suggestion**
   - API: Stockfish chess engine.
   - Input: Forsyth–Edwards Notation (FEN) string.
   - Output: Suggested move (e.g., e2 to e4).

4. **User Interface**
   - SwiftUI for designing an intuitive and visually appealing layout.
   - ARKit for guided chessboard alignment overlay.

## Anticipated Risks
| Risk                          | Mitigation Strategy                                    |
|-------------------------------|-------------------------------------------------------|
| Misalignment of chessboard    | Provide a guided square overlay for alignment.        |
| Low piece recognition accuracy| Augment the dataset and fine-tune the model.          |
| Performance issues            | Optimize ML model (e.g., quantization) and preprocessing pipeline. |
| Privacy concerns              | Perform all processing on-device; no images are uploaded to a server. |

## Legal and Social Issues
- **Privacy:** Ensure on-device processing to maintain user privacy.
- **Accessibility:** Incorporate features like text-to-speech for visually impaired users.
- **Ethics:** Avoid using proprietary datasets without permission.

## Initial Plans for First Release
1. **Tool Setup**
   - Use Xcode for app development.
   - Integrate CoreML and Stockfish APIs.

2. **Phase 1: Research and Planning (2 weeks)**
   - Collect and analyze datasets.
   - Define the architecture for ML model and app integration.

3. **Phase 2: Development (8 weeks)**
   - Design and implement the app interface.
   - Implement chessboard detection and piece recognition.
   - Integrate ARKit for camera functionality.

4. **Phase 3: Testing and Optimization (4 weeks)**
   - Conduct performance evaluations under diverse conditions.
   - Gather user feedback for improvements.

5. **Phase 4: Deployment (2 weeks)**
   - Publish the app on the App Store.
   - Create documentation and marketing materials.