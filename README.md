# Personal Profile Card

A responsive personal profile card built using HTML, CSS and JavaScript, developed with **OpenAI Codex** as part of a technical assignment.

The project presents my professional profile through a clean interface with interactive features and support for light and dark themes.

## Features

- Personal profile with my photograph as profile pic, introduction and professional skills and role.
- Technical skills: Python, Typescript/Javascript, React.js/Next.js (asked to show three).
- Light and dark mode with theme preference persistence.
- Copy Profile Card functionality (by triggering copy button).
- Download Profile Card as a PNG image (by using download button).
- Responsive layout for desktop and mobile devices.
- Smooth transitions and interactive UI elements (color grading and combination chosen for warmth).

## Tech Stack

- **HTML5** – Page structure.
- **CSS3** – Styling, themes and responsive design.
- **JavaScript** – Interactions and browser functionality.
- **Browser APIs** – Local Storage and Clipboard API.

## Project Structure

```text
PersonalProfileCard/
│
├── index.html       # Complete application (HTML, CSS and JS)
├── README.md        # Project's documentation
```

## Development Process

The application was developed using OpenAI Codex, following an iterative approach:

1. **Initial Generation:** Used the recruiter's suggested prompt to generate a responsive profile card in a single `index.html` file.
2. **Personalisation:** Replaced placeholder content with my name, professional role, profile photograph and technical skills.
3. **Feature Implementation:** Added Copy Profile Card and Download buttons as PNG functionality.
4. **UI Improvements:** Refined the layout, colours, spacing, hover effects and transitions.
5. **Theme Support:** Implemented light and dark modes while maintaining a consistent and persisting design.
6. **Troubleshooting:** Used Codex to investigate and resolve issues with the image export functionality.
7. **Testing:** Reviewed the functionality in a desktop browser and tested the layout and interactions on an actual mobile device.

## Running Locally

**Option 1: Open directly**

Clone the repository and open `index.html` in your browser.

```bash
git clone <repository-url>
cd PersonalProfileCard
```

**Option 2: Run using Python**

```bash
python -m http.server 8000
```

Open `http://localhost:8000` in your browser.

To test on a mobile device, connect both devices to the same Wi-Fi network and open:

```text
http://YOUR_LOCAL_IP:8000
```

## Testing

The following areas were checked:

- Profile information and photograph display.
- Light and dark theme switching.
- Theme preference persistence.
- Copy and PNG download functionality.
- Responsive behaviour on desktop and mobile.
- Visual consistency across both themes.

## Author

**Shivranjan Joshi**

Software Developer

[GitHub](https://github.com/Sjos21)

Image of the Profile card in light theme:
<img width="671" height="909" alt="image" src="https://github.com/user-attachments/assets/922310a5-7a2a-4d70-8573-b946618eb5b8" />

Image of the Profile card in dark theme:
<img width="653" height="907" alt="image" src="https://github.com/user-attachments/assets/725825af-5a2d-40f8-af24-8cc9cfcd7e2a" />


