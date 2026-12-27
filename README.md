TapKind is an offline assistive communication prototype designed to help people express needs using simple tapping rhythms instead of typing sentences or speaking. It focuses on classroom situations where students may find conventional communication methods difficult, slow, or inconvenient.

The idea is simple: three taps can communicate a message. A student can use different rhythms to ask a teacher to repeat an explanation, indicate that they have a question, or request a break. The application recognizes the rhythm, displays the predicted phrase, and allows the user to confirm it before speaking the message aloud. This gives the user control over what they communicate and when.

TapKind uses a machine learning algorithm called K-Nearest Neighbors (KNN) to compare timing patterns with known examples. Rather than relying only on fixed intervals, the model can accommodate differences in tapping speed. Users can also customize their phrases and train the application with examples of their own rhythms. When the prediction is uncertain, TapKind asks the user to retry instead of selecting an unreliable message.

The interface features a large tapping area and keyboard support through the spacebar. Processing happens locally in the browser, so rhythm recognition does not depend on an internet connection or an external AI service. If speech synthesis is unavailable, the recognized phrase remains visible, providing another way for users to communicate.

During development, simulated browser tests checked default rhythm recognition, slower tapping, uncertain inputs, and offline keyboard operation. These tests establish prototype functionality, although further evaluation with people who rely on assistive communication is needed.

TapKind is intended as an affordable, approachable experiment in alternative communication rather than a replacement for established accessibility tools. Future improvements could include rhythm practice, clearer visual feedback, additional customizable phrases, and testing with consenting users and accessibility specialists.

Developed by Chaitanya and Jayanth for ForgeHacks, with disclosed AI assistance, the project explores how simple interactions and lightweight machine learning can make technology more accessible. Our goal is to give students another way to participate in conversations, express themselves independently, and communicate their needs with greater confidence while keeping the experience straightforward, private, and adaptable.
