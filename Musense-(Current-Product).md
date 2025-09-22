## Example UI


<img width="912" height="569" alt="Screenshot 2025-09-22 at 1 13 33 PM" src="https://github.com/user-attachments/assets/2fd09ca9-2a9c-478f-8506-769c9b2132f6" />

## Coding

To develop an app for Apple Watch, the main tool we use is Xcode, Apple’s official integrated development environment (IDE). Xcode provides everything needed to design, code, test, and deploy watchOS apps. 
It includes:

* Interface Builder for creating the app’s UI (watch faces, notifications, complications, etc.).
* watchOS Simulator for testing your app on a virtual Apple Watch without needing the physical device.
* Integration with instruments for performance and memory testing.
* Direct deployment tools to run and debug apps on an actual Apple Watch.

## Functionalities

### Real time Lyrics Subtitle Feature

Users can use real-time lyrics display during concerts by  an intelligent content system. The application first confirms if the singer matches which music the user is listening, to make sure accurate lyric content. When it been confirmed, users can view the playing song lyrics directly in their screen. This function can solve the research finding that audiences desire “lyric access.”

### Colour Change Function

This function provides immersive visual feedback with concerts. Users can start a color-changing function when the system checks that the song has been changed. The system provides three levels based on user preference.
Low wave: Blue is very suitable for quiet music and increased immersion.
Medium wave: Medium-intensity color changes like yellow is very suitable for standard rock/pop concerts
High wave: Dynamic color responses like red, it's designed for high-energy electronic or festival environments
This multi-level function allows users to customise their experience while maintaining social awareness of users when they enjoy the concert.

### Social Mode Function

To solve the significant research finding about concert participation isolation, this function makes meaningful social connections by matching technology. Users can activate Bluetooth-based functions to find other participants with all music preferences. When a potential match is identified, both devices provide initial feedback and visual cues, followed by optional social information exchange. This function adds more interaction between different concert participants.

### Technical Implementation & User Experience

The system uses simple and straightforward logic for users to ensure they can choose the right function when they are in a noisy environment. All interactions are based on watchOS and rely on Bluetooth technology.

