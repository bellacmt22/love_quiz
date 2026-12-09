# 💕 Our Love Quiz

An interactive, full-stack romantic quiz and digital love-letter web application built from scratch with **Python** and **Flask**.

🔗 **Live Demo:** [love-quiz-bellong.onrender.com](https://love-quiz-bellong.onrender.com)

---

##  Features

* **Interactive 10-Question Quiz:** Dynamic routing that guides the user through custom questions, photo memories, and playful hints.
* **Animated Feedback:** Custom CSS keyframe animations (including a playful error shake for wrong answers) and interactive hint toggles.
* **Digital Love Letter & Victory Page:** Unlocks a personalized celebration screen and letter upon completing the quiz.
* **Mobile-First Responsive Design:** Built with fluid widths, dynamic padding, and CSS media queries so the glassmorphic card fits seamlessly on both desktop and mobile screens.

---

##  Tech Stack & Architecture

* **Backend:** Python 3, Flask (routing, template rendering, and quiz logic)
* **Frontend:** HTML5, CSS3 (Glassmorphism UI, Flexbox, CSS Animations)
* **Version Control:** Git & GitHub
* **Hosting & CI/CD:** Cloud-hosted on **Render** with automated builds triggered on every push to `main`

---

##  Project Structure

```text
love_quiz/
├── static/              # Photo memories and static assets
├── templates/           # Jinja2 HTML templates
│   ├── index.html       # Landing page
│   ├── question.html    # Dynamic quiz view
│   ├── victory.html     # Quiz completion celebration page
│   └── letter.html      # Digital love letter page
├── Test.py              # Main Flask application and route definitions
└── requirements.txt     # Python dependencies for cloud deployment
