# 🐍 Interactive Python Slides

An interactive web-based presentation built with Streamlit for teaching Python programming to absolute beginners. This application provides an engaging way to learn Python with live code examples, practice exercises, and interactive quizzes.

## ✨ Features

- **📊 Interactive Slides**: Navigate through 11 comprehensive Python topics
- **💻 Live Code Execution**: Run Python code examples directly in the browser
- **📝 Practice Exercises**: Hands-on practice sections for each topic
- **❓ Quick Quizzes**: Test your understanding with reflective questions
- **📥 Export Slides**: Download individual slides as Markdown files
- **🎯 Progress Tracking**: Visual progress bar to track your learning journey
- **⌨️ Keyboard Navigation**: Easy navigation with Previous/Next buttons

## 📚 Topics Covered

1. What is Python?
2. History of Python
3. Why Python?
4. Real-world Examples
5. Python Basics
6. Operators
7. Control Flow & Loops
8. Data Structures
9. Functions
10. Pandas Hands-on
11. Wrap-up & Next Steps

## 🚀 Getting Started

### Prerequisites

- Python 3.7 or higher
- pip (Python package installer)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/interactive-python-slides.git
   cd interactive-python-slides
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

### Running the Application

```bash
streamlit run streamlit.py
```

The application will open in your default web browser at `http://localhost:8501`

## 🎮 Usage

- **Navigation**: Use the sidebar radio buttons to jump to any slide
- **Previous/Next**: Click the Previous/Next buttons or use the sidebar controls
- **Run Code**: Toggle "Run sample code" on slides with code examples to execute them
- **Practice**: Switch to the "Practice" tab for hands-on exercises
- **Quiz**: Use the "Quick Quiz" tab to reflect on what you learned
- **Download**: Click the download button to export the current slide as Markdown

## 🛠️ Customization

You can easily customize the slides by editing the `slides` list in `streamlit.py`:

```python
slides: List[Slide] = [
    {
        "title": "Your Slide Title",
        "bullets": ["Point 1", "Point 2", "Point 3"],
        "image": None,  # Add path to image: "path/to/image.png"
        "code": 'print("Your code here")',
        "notes": "Speaker notes or additional information",
    },
    # Add more slides...
]
```

## 📦 Dependencies

- **streamlit** - Web framework for the presentation
- **pandas** - Data manipulation for examples and exercises

See `requirements.txt` for complete list of dependencies.

## 🤝 Contributing

Contributions are welcome! Feel free to:

- Add new slides or topics
- Improve existing content
- Fix bugs or typos
- Enhance the UI/UX
- Add new features

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Created by Akhil Naidu

## 🙏 Acknowledgments

- Built with [Streamlit](https://streamlit.io/)
- Designed for Python beginners and educators
- Inspired by the need for interactive learning materials

## 📸 Screenshots

_Add screenshots of your application here_

## 🔗 Links

- [Streamlit Documentation](https://docs.streamlit.io/)
- [Python Official Documentation](https://docs.python.org/)
- [Pandas Documentation](https://pandas.pydata.org/docs/)

---

Made with ❤️ for Python learners everywhere
