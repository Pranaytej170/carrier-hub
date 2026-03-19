# 🚀 Career Hub - All-in-One Job & Skill Development Platform

A modern web application to find internships, government jobs, analyze resumes, and get personalized learning roadmaps with AI-powered career guidance.

## ✨ Features

### 1. **Internship Finder** 💼
- Search internships from JSearch API
- Filter by role, location, and work mode
- View detailed job descriptions
- Apply directly or copy links

### 2. **Government Jobs** 🏛️
- Search across multiple government organizations:
  - UPSC (Civil Services - IAS, IPS, IFS)
  - SSC (Groups - CGL, CHSL, etc.)
  - DRDO (Defence Research)
  - ISRO (Space Programme)
  - Railways (All positions)
  - ATS & Banking (IBPS, SBI, etc.)
- Filter by category and keywords
- View salary, posts, and exam dates

### 3. **Resume Analyzer** 📄
- Upload resume (PDF, DOCX, TXT)
- Extract technical and soft skills
- Analyze skill gaps for target role
- AI-powered feedback and recommendations
- Contact information extraction

### 4. **Learning Roadmap** 🛣️
- Structured learning paths for:
  - Backend Engineer
  - Frontend Engineer
  - Full Stack Developer
  - Data Scientist
  - DevOps Engineer
- Phase-by-phase breakdown
- Recommended projects
- Resource suggestions

### 5. **AI Career Chat Bot** 💬
- Ask questions about career development
- Get skill recommendations
- Interview preparation tips
- Personalized career guidance

---

## 🛠️ Installation

### Prerequisites
- Python 3.8+
- pip (Python package manager)

### Step 1: Clone/Download Project
```bash
cd c:\Users\Pranay Kumar\OneDrive\Desktop\project
```

### Step 2: Install Dependencies
```bash
pip install -r requirements.txt
```

Or install individually:
```bash
pip install flask requests PyPDF2 python-docx google-generativeai
```

### Step 3: Configuration (Optional)

**For AI Features (Optional):**
If you want to use AI-powered resume feedback and chatbot:

1. Get free API key from [Google Generative AI](https://ai.google.dev)
2. Set environment variable:
```bash
set GOOGLE_GENERATIVE_AI_KEY=your_api_key_here
```

**JSearch API Key:**
- Already embedded in `internship_finder.py`
- No user input required

---

## 🚀 Running the Application

### Start the Flask Server
```bash
python app.py
```

You should see:
```
 * Running on http://127.0.0.1:5000
 * Debug mode: on
```

### Open in Browser
Visit: `http://localhost:5000`

---

## 📖 Usage Guide

### Tab 1: Internships 💼
1. Click "Internships" tab
2. Select filters (optional):
   - Role: Developer, Designer, Data Scientist, etc.
   - Location: City or region
   - Work Mode: Remote, On-site, Hybrid
3. Click "Search Now"
4. Click "Apply" to open job link or "Copy Link" to save

### Tab 2: Government Jobs 🏛️
1. Click "Government Jobs" tab
2. Select category:
   - UPSC, SSC, DRDO, ISRO, Railways, ATS
3. Enter search query (optional)
4. Click "Search Jobs"
5. View posts, exam dates, and salary details

### Tab 3: Resume Analyzer 📄
1. Click "Resume Analyzer" tab
2. Select target role (optional)
3. Upload resume (PDF, DOCX, or TXT)
4. View analysis:
   - Skills found
   - Missing essential skills
   - Recommendations
5. Use insights to improve your resume

### Tab 4: Learning Roadmap 🛣️
1. Click "Learning Roadmap" tab
2. Select target role
3. Click "Get Roadmap"
4. View phases with:
   - Required topics
   - Project ideas
   - Time estimates

### Tab 5: Career Chat 💬
1. Click "Career Chat" tab
2. Ask questions like:
   - "What skills do I need for backend engineering?"
   - "How to prepare for interviews?"
   - "What's a good learning path?"
3. Get AI-powered responses

---

## 📁 Project Structure

```
project/
├── app.py                          # Flask main application
├── internship_finder.py            # JSearch API integration
├── government_jobs.py              # Government job data
├── resume_parser.py                # Resume parsing & analysis
├── resume_analyzer_bot.py          # AI chatbot & roadmaps
├── requirements.txt                # Python dependencies
├── templates/
│   └── index.html                  # Main HTML template
├── static/
│   ├── style.css                   # Styling (glassmorphism)
│   └── script.js                   # Frontend logic
└── uploads/                        # Temporary resume uploads
```

---

## 🔧 API Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/` | GET | Home page |
| `/api/search` | POST | Search internships |
| `/api/government-jobs` | POST | Search government jobs |
| `/api/government-categories` | GET | Get job categories |
| `/api/upload-resume` | POST | Upload & analyze resume |
| `/api/get-roadmap` | POST | Get learning roadmap |
| `/api/chat-bot` | POST | Chat with AI |
| `/api/resume-feedback` | POST | Get AI feedback |

---

## 🎨 Design Features

- **Glassmorphism UI**: Modern frosted glass effect
- **Responsive Design**: Works on desktop, tablet, mobile
- **Smooth Animations**: Button glows, transitions, sliding effects
- **Dark Theme**: Eye-friendly with cyan/blue accents
- **Real-time Search**: Instant results and filtering

---

## 🤖 AI Features

### Resume Analysis
- Extracts technical and soft skills
- Identifies skill gaps for target role
- Provides actionable recommendations
- Extracts contact information

### Learning Roadmap
- Phase-based learning paths
- Project-based learning
- Time estimates
- Resource recommendations

### Career Chat Bot
- Answer career-related questions
- Provide guidance based on resume analysis
- Interview preparation tips
- Skill development suggestions

---

## 📝 Supported Resume Formats

✅ PDF (.pdf)
✅ Word Documents (.docx)
✅ Text Files (.txt)

Maximum file size: 10MB

---

## ⚙️ Configuration

### Debug Mode
To disable debug mode for production:
```python
# In app.py, change:
app.run(debug=True, port=5000)
# To:
app.run(debug=False, port=5000)
```

### Port Change
To run on different port:
```bash
python app.py --port 8080
```

Or modify in `app.py`:
```python
app.run(debug=True, port=8080)
```

---

## 🐛 Troubleshooting

### Issue: Module not found errors
**Solution:** Install dependencies
```bash
pip install -r requirements.txt
```

### Issue: Port 5000 already in use
**Solution:** Change port in app.py or stop other services using port 5000

### Issue: Resume upload fails
**Solution:** 
- Check file format (PDF, DOCX, TXT only)
- File size should be under 10MB
- Ensure correct permissions on uploads folder

### Issue: Government jobs showing empty
**Solution:** Try different category or remove filters

### Issue: AI chat not responding
**Solution:** 
- Ensure google-generativeai is installed
- If API key not set, bot will use fallback responses
- Check internet connection

---

## 📊 Tech Stack

**Backend:**
- Flask (Python web framework)
- JSearch API (Job listings)
- Google Generative AI (Chatbot & analysis)

**Frontend:**
- HTML5
- CSS3 (Glassmorphism, animations)
- Vanilla JavaScript

**Data Processing:**
- PyPDF2 (PDF parsing)
- python-docx (Word document parsing)
- Regular expressions (Text extraction)

---

## 📈 Future Enhancements

- [ ] User authentication & profiles
- [ ] Save favorite jobs
- [ ] Resume templates
- [ ] Interview preparation module
- [ ] Salary comparison tool
- [ ] Company reviews & ratings
- [ ] Video interview prep
- [ ] Skill assessment tests

---

## 🤝 Contributing

Feel free to fork, modify, and improve this project!

---

## 📄 License

Open source project - feel free to use and modify

---

## 📧 Support

For issues or suggestions:
1. Check troubleshooting section
2. Review error messages in terminal
3. Ensure all dependencies are installed

---

## 🎉 Get Started Now!

1. Install dependencies: `pip install -r requirements.txt`
2. Run app: `python app.py`
3. Visit: `http://localhost:5000`
4. Start exploring opportunities!

**Your journey to career success starts here! 🚀**
