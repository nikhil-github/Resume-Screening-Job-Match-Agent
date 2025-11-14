# AI Resume Screening Agent

An intelligent resume screening system that uses Google Gemini AI to parse resumes and match them with job descriptions. This application helps recruiters efficiently shortlist candidates based on skill matching and relevance.

## Features

- 📄 **Multi-format Resume Support**: Upload PDF, DOC, DOCX, and TXT files
- 🤖 **AI-Powered Analysis**: Uses Google Gemini to extract skills, experience, and education
- 🎯 **Intelligent Matching**: Calculates match scores between resumes and job descriptions
- 📊 **Interactive Dashboard**: Beautiful UI with filtering, sorting, and pagination
- 📥 **CSV Export**: Export results for further analysis
- 🚀 **Fast & Efficient**: Real-time processing with progress indicators

## Architecture

### Frontend
- **HTML/CSS/JavaScript**: Vanilla JS with Tailwind CSS
- **File Upload**: Drag-and-drop or click to upload
- **Real-time Results**: Dynamic table with search, filter, and sort

### Backend
- **FastAPI**: Python web framework for the API
- **Google Gemini**: Free AI model for resume parsing and matching
- **Document Parsing**: PyPDF2 and python-docx for text extraction

## Setup Instructions

### Prerequisites

1. **Python 3.8+** installed on your system
2. **Google Gemini API Key** (free tier available)
   - Get your API key from: https://makersuite.google.com/app/apikey
   - Or visit: https://aistudio.google.com/app/apikey

### Installation

1. **Clone or navigate to the project directory**:
   ```bash
   cd Resume-Screening-Job-Match-Agent
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up Google Gemini API Key**:
   
   **Option 1: Using .env file (Recommended)**
   ```bash
   cp .env.example .env
   # Then edit .env and add your API key
   ```
   
   **Option 2: Environment variable**
   ```bash
   export GEMINI_API_KEY="your-api-key-here"
   ```
   
   Or on Windows:
   ```cmd
   set GEMINI_API_KEY=your-api-key-here
   ```

   For permanent setup, add to your `~/.bashrc` or `~/.zshrc`:
   ```bash
   echo 'export GEMINI_API_KEY="your-api-key-here"' >> ~/.bashrc
   source ~/.bashrc
   ```
   
   **Get your free API key from**: https://aistudio.google.com/app/apikey

5. **Start the backend server**:
   ```bash
   python app.py
   ```
   
   Or using uvicorn directly:
   ```bash
   uvicorn app:app --reload --host 0.0.0.0 --port 8000
   ```

   The API will be available at: `http://localhost:8000`

6. **Open the frontend**:
   - Simply open `index.html` in your browser
   - Or use a local server:
     ```bash
     python -m http.server 8080
     ```
     Then visit: `http://localhost:8080`

## API Endpoints

### Health Check
```
GET /health
```
Returns API health status.

### Analyze Resumes
```
POST /api/analyze
```

**Request:**
- `files`: Multipart form data with resume files
- `job_description`: Text field with job description (minimum 50 characters)

**Response:**
```json
{
  "candidates": [
    {
      "id": 1,
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+1 234 567 8900",
      "skills": ["Python", "JavaScript", "React"],
      "score": 85,
      "status": "shortlisted",
      "topMatches": ["Python", "JavaScript", "React"],
      "reasoning": "Strong match with required skills...",
      "experience": "5 years of software development...",
      "education": "BS in Computer Science..."
    }
  ],
  "job_description_summary": "Analyzed 3 resumes"
}
```

## Usage

1. **Start the backend server** (see Setup Instructions)

2. **Open the frontend** (`index.html`)

3. **Upload Resumes**:
   - Click the upload area or drag and drop resume files
   - Supported formats: PDF, DOC, DOCX, TXT
   - Maximum file size: 10MB per file

4. **Enter Job Description**:
   - Paste the job description in the text area
   - Minimum 50 characters required

5. **Analyze**:
   - Click "Analyze Resumes" button
   - Wait for processing (AI analysis may take 10-30 seconds per resume)

6. **Review Results**:
   - View candidates sorted by match score
   - Use search and filters to narrow down results
   - Click "View" to see detailed candidate information
   - Export results to CSV if needed

## Configuration

### Backend Port
Default port is 8000. To change it, modify the last line in `app.py`:
```python
uvicorn.run(app, host="0.0.0.0", port=8000)
```

### CORS Settings
For production, update CORS settings in `app.py`:
```python
allow_origins=["http://localhost:8080", "https://yourdomain.com"]
```

### Gemini Model
The default model is `gemini-pro` (free tier). You can change it in `app.py`:
```python
model = genai.GenerativeModel('gemini-pro')  # Standard free tier model
# Alternative: gemini-1.5-pro (may have usage limits)
```

**Note**: If you get a 404 error about the model not being found, try:
- `gemini-pro` (most common free tier)
- `gemini-1.5-pro` (newer model, may have limits)
- Check available models at: https://aistudio.google.com/app/apikey

## Troubleshooting

### API Key Issues
- Ensure `GEMINI_API_KEY` environment variable is set
- Verify the API key is valid at https://aistudio.google.com

### File Upload Errors
- Check file size (max 10MB)
- Ensure file format is supported (PDF, DOC, DOCX, TXT)
- For DOC files, ensure they're not corrupted

### Processing Errors
- Check backend logs for detailed error messages
- Ensure internet connection for Gemini API calls
- Some resumes may fail to parse - check the error message

### Model Not Found Errors (404)
If you see errors like "models/gemini-pro is not found":
1. **Update the google-generativeai library**:
   ```bash
   pip install --upgrade google-generativeai
   ```
2. **Restart the server** - it will automatically detect available models
3. The code will try multiple model names and use the first available one
4. Check the server startup logs to see which model is being used

### CORS Errors
- Ensure backend is running on the correct port
- Check CORS settings in `app.py`
- Use a local server for the frontend instead of opening HTML directly

## Project Structure

```
Resume-Screening-Job-Match-Agent/
├── app.py                 # FastAPI backend server
├── requirements.txt       # Python dependencies
├── index.html            # Frontend HTML
├── assets/
│   ├── main.js           # Frontend JavaScript
│   └── utils/
│       └── csv.js        # CSV export utility
└── README.md             # This file
```

## Technology Stack

- **Frontend**: HTML5, Tailwind CSS, Vanilla JavaScript
- **Backend**: Python 3.8+, FastAPI
- **AI/ML**: Google Gemini API
- **Document Processing**: PyPDF2, python-docx

## License

This project is for educational and demonstration purposes.

## Support

For issues or questions:
1. Check the troubleshooting section
2. Review backend logs for error details
3. Verify API key and internet connection

## Future Enhancements

- [ ] Batch processing for large volumes
- [ ] Resume storage and management
- [ ] Advanced filtering options
- [ ] Email notifications
- [ ] Integration with ATS systems
- [ ] Multi-language support

# Resume-Screening-Job-Match-Agent
