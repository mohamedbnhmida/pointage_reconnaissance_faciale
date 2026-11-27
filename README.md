<p align="center"><img src="media/banner.png" alt="Face Recognition Attendance" width="100%"></p>

# Face Recognition Attendance

Attendance system based on face recognition. Employees clock in and out in front of a camera on a Raspberry Pi; an
Android app lets employees follow their attendance and send claims, and a web back office lets the HR manager manage
staff and absences.

## Screenshots

| Sign in | Clock in and out | Claim to HR | Settings |
|:---:|:---:|:---:|:---:|
| <img src="media/screenshots/login.png" alt="Sign in" width="200"> | <img src="media/screenshots/clock_in.png" alt="Clock in and out" width="200"> | <img src="media/screenshots/claim.png" alt="Claim to HR" width="200"> | <img src="media/screenshots/settings.png" alt="Settings" width="200"> |

## Repository

| Path | Contents |
|---|---|
| `Code_Source_Python/` | Raspberry Pi side: `creer_modele.py` enrols faces, `pointage.py` recognises them and records attendance, with voice feedback |
| `Code_Source_Android/` | Android app (Java): sign in, attendance, claims, settings |
| `Code_Source_Web/` | PHP web service and MySQL schema (`pointage.sql`), email notifications with PHPMailer |
| `Docs/` | Report, presentation, demo video and Android APK |

## How it works

1. `creer_modele.py` captures an employee's face and stores its encoding.
2. `pointage.py` reads the camera with OpenCV, finds faces with `face_recognition` and compares them to the known encodings.
3. A match is posted to `pointer.php`, which records the attendance, and the Pi confirms out loud (gTTS).

## Tech stack

Python · OpenCV · face_recognition · gTTS · Raspberry Pi · Android (Java) · PHP · MySQL.
