# 🎯 Resume Ranker AI

An intelligent resume ranking system that uses **AI/ML techniques** to match candidate resumes against job descriptions. Built with **FastAPI**, **React**, and **scikit-learn**.

![Resume Ranker AI](https://img.shields.io/badge/AI-Powered-blue)
![Python](https://img.shields.io/badge/Python-3.11+-green)
![React](https://img.shields.io/badge/React-18+-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Latest-teal)

## ✨ Features

- 📄 **PDF Resume Parsing** - Extract text from PDF resumes using pdfminer.six
- 🤖 **AI-Powered Matching** - TF-IDF vectorization and cosine similarity for intelligent ranking
- 🎨 **Modern UI** - Beautiful gradient design with Tailwind CSS
- ⚡ **Fast Processing** - Async FastAPI backend for quick results
- 📊 **Visual Results** - Color-coded match scores with animated progress bars
- 🏆 **Ranked Output** - Candidates sorted from best to worst match
- 🔄 **Drag & Drop** - Easy file upload with drag-and-drop support

## 🛠️ Tech Stack

### Backend
- **Python 3.11+**
- **FastAPI** - High-performance async web framework
- **Uvicorn** - ASGI server
- **scikit-learn** - TF-IDF vectorization & cosine similarity
- **pdfminer.six** - PDF text extraction

### Frontend
- **React 18** - UI library
- **Vite** - Build tool & dev server
- **Tailwind CSS** - Styling framework
- **Axios** - HTTP client

## 🚀 Quick Start

### Prerequisites
- Python 3.11 or higher
- Node.js 18 or higher
- npm or yarn

### Backend Setup

```powershell
# Navigate to project directory
cd d:\kishore_kd

# Create virtual environment (optional but recommended)
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# Install Python dependencies
pip install -r backend/requirements.txt

# Start the backend server
python -m uvicorn backend.main:app --reload --port 8000
```

Backend will be available at: **http://localhost:8000**

### Frontend Setup

```powershell
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

Frontend will be available at: **http://localhost:5173**

## 📖 Usage

1. **Open the Application**
   - Navigate to http://localhost:5173

2. **Paste Job Description**
   - Copy your job description and paste it into the left text area

3. **Upload Resumes**
   - Drag & drop PDF resumes or click to browse
   - Multiple files supported

4. **Get Results**
   - Click "Rank Resumes" button
   - View ranked candidates with match percentages
   - Color-coded results:
     - 🟢 Green (>70%) = Excellent Match
     - 🟡 Yellow (50-70%) = Good Match
     - 🔴 Red (<50%) = Potential Match

## 📁 Project Structure

```
resume-ranker/
├── backend/
│   ├── main.py              # FastAPI application
│   └── requirements.txt     # Python dependencies
├── frontend/
│   ├── src/
│   │   ├── App.jsx         # Main React component
│   │   ├── main.jsx        # React entry point
│   │   └── index.css       # Tailwind styles
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── postcss.config.js
├── sample_data/
│   ├── job_description.txt  # Sample job description
│   ├── *.pdf                # Sample resume PDFs
│   ├── create_pdfs.py       # PDF generation script
│   └── README.md            # Sample data documentation
├── .gitignore
└── README.md
```

## 🧪 Testing with Sample Data

The project includes 5 sample resumes and a job description for testing:

```powershell
# Sample resumes are in sample_data/ folder
cd sample_data

# Test with the provided samples:
# 1. Copy content from job_description.txt
# 2. Upload all 5 PDF files
# 3. Click "Rank Resumes"

Expected ranking:
1. Sarah Chen (~90-95%) - Perfect full-stack + ML match
2. Jennifer Wong (~75-80%) - Strong ML, limited frontend
3. David Kim (~70-75%) - Excellent backend, no frontend/ML
4. Michael Rodriguez (~60-65%) - Good full-stack, no ML
5. Alex Thompson (~45-50%) - Frontend only
```

## 🔬 How It Works

### Algorithm

1. **Text Extraction** - Extract text from PDF resumes using pdfminer.six
2. **Preprocessing** - Clean text (remove special characters, normalize whitespace)
3. **Vectorization** - Convert job description and resumes to TF-IDF vectors
4. **Similarity Calculation** - Compute cosine similarity between JD and each resume
5. **Ranking** - Sort candidates by similarity score (descending)

### API Endpoint

**POST** `/rank`
- **Input**: `multipart/form-data`
  - `job_description` (string): Job description text
  - `files` (files): Multiple PDF resume files
- **Output**: JSON with ranked results
  ```json
  {
    "results": [
      {"filename": "resume1.pdf", "score": 85.5},
      {"filename": "resume2.pdf", "score": 72.3}
    ]
  }
  ```

## 🎨 UI Features

- **Gradient Design** - Modern indigo/purple/pink color scheme
- **Responsive Layout** - Works on desktop and mobile
- **Animated Progress Bars** - Smooth transitions and animations
- **Medal System** - 🥇🥈🥉 for top 3 candidates
- **Real-time Feedback** - Loading states and error handling
- **Character Counter** - Shows job description length
- **File Management** - Add/remove files before ranking

## 🔧 Configuration

### Backend (FastAPI)
- Default port: `8000`
- CORS enabled for `http://localhost:5173`
- Auto-reload enabled for development

### Frontend (Vite)
- Default port: `5173`
- API endpoint: `http://localhost:8000`
- Hot module replacement enabled

## 📊 Performance

- Handles multiple resumes simultaneously
- Async processing for fast results
- TF-IDF vectorization is computationally efficient
- Typical response time: < 3 seconds for 5 resumes

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📝 License

This project is open source and available under the MIT License.

## 👨‍💻 Author

Built with ❤️ using AI-powered development tools

## 🙏 Acknowledgments

- FastAPI for the amazing web framework
- scikit-learn for ML capabilities
- pdfminer.six for PDF parsing
- React and Vite for the frontend stack
- Tailwind CSS for beautiful styling

---

**Note**: This is a demonstration project. For production use, consider adding:
- User authentication
- Database for storing results
- Advanced NLP preprocessing (lemmatization, stop words removal)
- OCR support for scanned PDFs
- File size limits and validation
- Rate limiting
- Error logging and monitoring
