# 🎯 Career Guide Platform

> A comprehensive career guidance platform helping users discover career paths, develop skills, and plan their professional journey through personalized assessments and AI-powered recommendations.

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask](https://img.shields.io/badge/Flask-3.0.0-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Demo](#demo)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [Customization](#customization)
- [Contributing](#contributing)
- [License](#license)

## 🌟 Overview

Career Guide is an interactive web application designed to help students and professionals discover their ideal career paths. Through a comprehensive survey-based assessment, users receive personalized recommendations for careers, skills to develop, courses to take, and companies to target.

### Key Benefits

- **Personalized Career Matching**: AI-powered recommendations based on your interests, skills, and goals
- **Skill Development Roadmap**: Clear guidance on which skills to develop for your chosen career
- **Curated Learning Resources**: Handpicked courses from top platforms (Coursera, Udemy, TechVedu, etc.)
- **Company Recommendations**: Discover companies aligned with your career aspirations
- **Progress Tracking**: Save and revisit your career plan anytime

## ✨ Features

### 🎨 User Interface
- **Modern, Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Interactive Animations**: Smooth transitions and engaging visual effects
- **Progress Tracking**: Real-time survey completion indicator
- **Dark/Light Theme**: Eye-friendly color scheme with purple gradient accents

### 📊 Survey System
- **6-Step Assessment**: Comprehensive evaluation covering:
  - Personal Information (name, email, age, education level)
  - Academic Interests (favorite subjects)
  - Field Preferences (technical vs creative)
  - Work Type Preferences (people, data, problem-solving, creative)
  - Career Priorities (salary, work-life balance, passion, growth)
  - Additional Interests & Learning Preferences

- **Smart Validation**: Client and server-side form validation
- **User-Friendly Flow**: Step-by-step guidance with back/next navigation

### 🤖 Recommendation Engine
- **Multi-Factor Analysis**: Considers 10+ parameters for accurate matching
- **Diverse Career Paths**: Covers technical, creative, business, and hybrid roles
- **Experience-Based Matching**: Recommendations tailored to beginner/intermediate/advanced levels
- **Industry-Specific Guidance**: Specialized paths for data science, web development, design, etc.

### 💾 Data Management
- **SQLite Database**: Efficient local storage for user data
- **Secure Data Handling**: Validated inputs and sanitized database queries
- **Data Persistence**: All survey responses and recommendations saved
- **JSON API**: RESTful endpoints for data retrieval

## 🎬 Demo

### Homepage
- Animated hero section with call-to-action
- Feature highlights and benefits
- Smooth scroll animations

### Survey Page
- 6-step interactive questionnaire
- Progress bar and step indicators
- Multi-select options with icons
- Form validation feedback

### Results Page
- Top 8 career recommendations
- 12 essential skills to develop
- 10 curated courses with platform links
- 10 recommended companies
- Download/Print functionality
- Confetti celebration animation

## 🚀 Installation

### Prerequisites

- Python 3.8 or higher
- pip (Python package manager)
- Git (optional, for cloning)

### Step-by-Step Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/career-guide.git
   cd career-guide
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   # Windows
   python -m venv venv
   venv\Scripts\activate

   # macOS/Linux
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the application**
   ```bash
   python app.py
   ```

5. **Access the application**
   - Open your browser and navigate to: `http://localhost:5000`

## 💻 Usage

### Taking the Survey

1. Visit the homepage at `http://localhost:5000`
2. Click **"Take the Survey"** button
3. Complete all 6 steps:
   - Enter personal information
   - Select favorite subjects
   - Choose field preference
   - Select work type
   - Set career priorities
   - Add additional interests (optional)
4. Click **"Submit Survey"**
5. View your personalized results

### Viewing Results

- **Careers**: Browse through recommended career paths
- **Skills**: Review essential skills you need to develop
- **Courses**: Access curated learning resources with direct platform links
- **Companies**: Discover target companies for your career
- **Actions**: Download PDF or print your results

## 📁 Project Structure

```
Career_Guide/
├── app.py                      # Flask application & recommendation engine
├── requirements.txt            # Python dependencies
├── instance.db                 # SQLite database (auto-generated)
│
├── static/
│   ├── css/
│   │   ├── style.css          # Compiled CSS styles
│   │   └── style.scss         # SCSS source files
│   └── js/
│       ├── main.js            # Homepage functionality
│       ├── survey.js          # Survey form logic
│       └── results.js         # Results page logic
│
├── templates/
│   ├── index.html             # Homepage template
│   ├── survey.html            # Survey page template
│   └── results.html           # Results page template
│
└── notes/
    ├── ENHANCED_FEATURES.md   # Feature documentation
    ├── ENHANCEMENTS_SUMMARY.md # Development summary
    ├── QUICK_START.md         # Quick start guide
    └── README.md              # Notes & documentation
```

## 🛠️ Technologies Used

### Backend
- **Flask 3.0.0**: Web framework
- **SQLite3**: Database management
- **Python 3.8+**: Core programming language
- **JSON**: Data interchange format

### Frontend
- **HTML5**: Semantic markup
- **CSS3/SCSS**: Styling and animations
- **JavaScript (ES6+)**: Client-side interactivity
- **Responsive Design**: Mobile-first approach

### Libraries & Tools
- **Pandas 2.1.3**: Data manipulation (future analytics)
- **Werkzeug 3.0.1**: WSGI utilities

## 📡 API Documentation

### Submit Survey
**Endpoint**: `POST /api/submit-survey`

**Request Body**:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "age": 22,
  "education_level": "Bachelor's Degree",
  "favorite_subjects": "Computer Science, Mathematics",
  "field_preference": "Technical",
  "work_type": "Problem-solving",
  "priority": "High Salary",
  "learning_style": "Online Courses",
  "experience_level": "Intermediate",
  "time_commitment": "10-20 hours/week",
  "career_timeline": "Within 1 year",
  "collaboration_preference": "Team",
  "work_environment": "Remote",
  "other_interests": "Artificial Intelligence",
  "dream_companies": "Google, Microsoft"
}
```

**Response**:
```json
{
  "success": true,
  "recommendations": {
    "careers": ["Software Engineer", "Data Scientist", ...],
    "skills": ["Python", "Machine Learning", ...],
    "courses": ["Machine Learning - Coursera", ...],
    "companies": ["Google", "Microsoft", ...]
  }
}
```

## 🗄️ Database Schema

### Users Table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    email TEXT NOT NULL,
    age INTEGER,
    education_level TEXT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### Survey Responses Table
```sql
CREATE TABLE survey_responses (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    favorite_subjects TEXT,
    field_preference TEXT,
    work_type TEXT,
    priority TEXT,
    learning_style TEXT,
    experience_level TEXT,
    time_commitment TEXT,
    career_timeline TEXT,
    collaboration_preference TEXT,
    work_environment TEXT,
    other_interests TEXT,
    dream_companies TEXT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users (id)
);
```

### Recommendations Table
```sql
CREATE TABLE recommendations (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id INTEGER,
    careers TEXT,
    skills TEXT,
    courses TEXT,
    companies TEXT,
    timestamp DATETIME DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users (id)
);
```

## 🎨 Customization

### Adding New Career Paths

Edit `app.py` in the `get_career_recommendations()` function:

```python
if 'blockchain' in subjects or 'crypto' in other_interests:
    careers.extend(['Blockchain Developer', 'Smart Contract Engineer'])
    skills.extend(['Solidity', 'Web3.js', 'Ethereum'])
    courses.extend(['Blockchain Specialization - Coursera'])
    companies.extend(['Coinbase', 'Binance', 'ConsenSys'])
```

### Changing Theme Colors

Edit `static/css/style.css`:

```css
:root {
    --primary: #667eea;       /* Primary purple */
    --secondary: #764ba2;     /* Secondary purple */
    --accent: #43e97b;        /* Green accent */
    --bg-dark: #1a1a2e;       /* Dark background */
}
```

### Modifying Survey Questions

Edit `templates/survey.html` to add/remove questions in any step.

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Development Guidelines

- Follow PEP 8 for Python code
- Use semantic HTML
- Keep JavaScript modular
- Add comments for complex logic
- Test thoroughly before submitting

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Career guidance logic inspired by industry best practices
- Course recommendations from Coursera, Udemy, TechVedu, Tap Academy, and BYJU'S
- UI design inspired by modern web design trends
- Community feedback and contributions

## 📞 Contact & Support

- **Issues**: [GitHub Issues](https://github.com/yourusername/career-guide/issues)
- **Discussions**: [GitHub Discussions](https://github.com/yourusername/career-guide/discussions)
- **Email**: your.email@example.com

## 🗺️ Roadmap

- [ ] User authentication and profiles
- [ ] Dashboard for tracking progress
- [ ] Career comparison tool
- [ ] Email recommendations feature
- [ ] Social media sharing
- [ ] Machine learning-based recommendations
- [ ] Mobile app (React Native)
- [ ] Multi-language support
- [ ] Video course previews
- [ ] Career mentor matching

---

<div align="center">

**Made with ❤️ for aspiring professionals**

⭐ Star this repo if you found it helpful!

[Report Bug](https://github.com/yourusername/career-guide/issues) · [Request Feature](https://github.com/yourusername/career-guide/issues)

</div>
