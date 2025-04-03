# **Introduction**

The fe24-vc-slutprojekt **GritMessage** is a collaborative project with the goal of contributing to a repo through forking. 
Each group has contributed to external repos through forking, thereby sharing their features without being contributors.
The project is a dynamic messaging board where users can interact with messages in various ways, showcasing a wide range of features contributed by multiple developers.
We are using Firebase Realtime Database for this project.

The messaging board includes the following features:
* **Post Messages:** Users can post messages to the board.
* **Dark Mode:** Toggle between light and dark themes.
* **Profanity Filter:** Alerts on inappropriate language.
* **Pin Messages:** Keep important messages fixed in place.
* **Shuffle Messages:** Randomize the position of messages on the board.
* **Like and Dislike:** React to messages with likes or dislikes.
* **Search Functionality:** Search for specific messages.
* **Message Length Limitation:** Restrict the maximum length of messages.
* **Random Effects:** Add vibrancy with random border colors, shake effects, fireworks when posting, and more.

These features make the board interactive, user-friendly, and visually engaging.

---

## Purpose
This project was created as part of the Version Control course at Grit Academy.
Our idea was to create an interactive, user-friendly, and visually engaging messageboard.

---

### The Group
Group 2 consists of:
| Developer           |
|----------------------|
| **Adrian Tayeh**  |
| **Gustav Vingren** |
| **Ida Lindkvist**   |
| **Liiban Abdulle** | 

---

### Planing and communication
We have primarily communicated via Discord.
To ensure that no key points were missed, the project leader has verified that all course requirements have been met, with assistance from the rest of the group.

---

## Technologies

GritMessage is built with HTML, CSS, and JavaScript.

The web application is responsive and includes a dark mode feature, as well as dynamic navigation for easy access to all pages.

---

# **Projektstruktur**
Denna sektion ger en översikt av hur NASA Explorer är organiserat, inklusive mappstruktur och viktiga filer.

## Övergripande struktur
**NASA-Explorer**
* CSS - Stilmallar (CSS-filer)
* images - Bilder och ikoner
* js - JavaScript-filer
* subpages - Undersidor (APOD, Mars, About)
* index.html - Startsidan
* main.js - Huvudscript för API-anrop och funktionalitet
* README.md - Dokumentation
* Wiki - Dokumentation

## Viktiga filer och mappar 
- **`index.html`** – Startsidan med navigation och välkomsttext.  
- **`subpages/apod.html`** – Sida för Astronomy Picture of the Day (APOD).  
- **`subpages/mars.html`** – Sida för Mars Rover Photos, inklusive bildval baserat på kamera. 
- **`subpages/about.html`** – Information om projektet och teamet. 
- **`css/style.css`** – Huvudstil för hela webbplatsen, inklusive layout, färger och dark mode. 
- **`main.js`** – Hämtar data från NASA:s API:er (APOD och Mars Rover). Hanterar navigation och interaktivitet. Implementerar dark mode och andra UI-funktioner.


