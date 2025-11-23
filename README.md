# Resume-Job Matching System - Complete Documentation

## 📋 Table of Contents

1. [Project Overview](#project-overview)
2. [System Architecture](#system-architecture)
3. [Technology Stack](#technology-stack)
4. [Project Structure](#project-structure)
5. [Backend Architecture](#backend-architecture)
6. [Frontend Architecture](#frontend-architecture)
7. [Database Design](#database-design)
8. [API Documentation](#api-documentation)
9. [Data Flow](#data-flow)
10. [Features](#features)
11. [Setup Instructions](#setup-instructions)
12. [Usage Guide](#usage-guide)

---

## 🎯 Project Overview

**Resume-Job Matching System** is a comprehensive web application that uses AI-powered vector embeddings and weighted scoring algorithms to match user resumes with job listings. The system provides:

- **Intelligent Matching**: Uses semantic similarity (vector embeddings) combined with rule-based scoring
- **Data Persistence**: PostgreSQL database with JSONB storage
- **User Management**: View, edit, and manage resume submission history
- **Real-time Processing**: Fast matching with cached embeddings
- **Professional UI**: Modern, responsive frontend built with Next.js

---

## 🏗️ System Architecture

### High-Level Architecture

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│   Frontend      │         │    Backend      │         │   Database      │
│   (Next.js)     │◄───────►│   (FastAPI)     │◄───────►│  (PostgreSQL)   │
│                 │  HTTP   │                 │  SQL    │                 │
│  - React 19     │         │  - Python 3.14  │         │  - JSONB        │
│  - Tailwind CSS │         │  - SQLAlchemy   │         │  - Indexed      │
└─────────────────┘         └─────────────────┘         └─────────────────┘
                                      │
                                      │
                            ┌─────────▼─────────┐
                            │  ML Model         │
                            │  (sentence-       │
                            │   transformers)   │
                            └───────────────────┘
```

### Complete Data Flow

```
1. USER FILLS FORM (Frontend)
   ↓
2. FORM DATA → POST /api/match-resume (HTTP Request)
   ↓
3. BACKEND RECEIVES REQUEST
   ├─ Validates data (Pydantic models)
   ├─ Generates resume embedding (sentence-transformers)
   ├─ Calculates cosine similarity with all jobs
   ├─ Applies weighted scoring algorithm
   └─ Returns top 3 matches
   ↓
4. BACKEND SAVES TO DATABASE
   ├─ Creates ResumeSubmission record
   ├─ Stores resume_data (JSONB)
   └─ Stores match_results (JSONB)
   ↓
5. RESPONSE SENT TO FRONTEND
   ↓
6. FRONTEND DISPLAYS RESULTS
   ├─ Shows top 3 job matches
   ├─ Displays score breakdowns
   └─ Allows navigation to history
```

---

## 🛠️ Technology Stack

### Backend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.14 | Programming language |
| **FastAPI** | 0.121.3 | Web framework (async, fast, modern) |
| **Uvicorn** | 0.38.0 | ASGI server |
| **SQLAlchemy** | 2.0.0+ | ORM for database operations |
| **psycopg2-binary** | 2.9.0+ | PostgreSQL adapter |
| **sentence-transformers** | 5.1.2 | ML library for embeddings |
| **scikit-learn** | 1.7.2 | Machine learning utilities |
| **numpy** | 2.3.5 | Numerical computing |
| **Pydantic** | 2.12.4 | Data validation and settings |
| **PostgreSQL** | Latest | Relational database with JSONB |

### Frontend Technologies

| Technology | Version | Purpose |
|------------|---------|---------|
| **Next.js** | 16.0.3 | React framework (SSR, routing) |
| **React** | 19.2.0 | UI library |
| **Tailwind CSS** | 4.0+ | Utility-first CSS framework |
| **JavaScript** | ES6+ | Programming language |

### Machine Learning

| Component | Model | Purpose |
|-----------|-------|---------|
| **Embedding Model** | all-MiniLM-L6-v2 | Generates 384-dimensional vectors |
| **Similarity Metric** | Cosine Similarity | Measures semantic similarity |
| **Scoring Algorithm** | Weighted Multi-factor | Combines multiple criteria |

---

## 📁 Project Structure

```
project-root/
├── backend-bridge/
│   ├── main.py              # FastAPI application & endpoints
│   ├── models.py            # Pydantic request/response models
│   ├── db_models.py         # SQLAlchemy database models
│   ├── database.py          # Database configuration & session
│   ├── matcher.py           # Core matching algorithm
│   ├── utils.py             # Helper functions (scoring, normalization)
│   ├── jobs.json            # Job listings data (50+ jobs)
│   ├── resume.json          # Sample resume data
│   └── requirements.txt     # Python dependencies
│
└── frontend-bridge/
    └── frontend-bridge-fyp/
        └── src/
            └── app/
                ├── page.js              # Home page (form)
                ├── results/
                │   └── page.js          # Results display page
                ├── history/
                │   └── page.js          # Submission history page
                ├── edit/
                │   └── [id]/
                │       └── page.js      # Edit submission page
                ├── components/
                │   └── ResumeForm.js    # Reusable form component
                └── globals.css          # Global styles
```

---

## 🔧 Backend Architecture

### 1. Main Application (`main.py`)

**Purpose**: FastAPI application entry point with all API endpoints

**Key Components**:
- **Lifespan Manager**: Initializes database and loads job embeddings on startup
- **CORS Middleware**: Allows frontend to communicate with backend
- **API Endpoints**: RESTful endpoints for all operations

**Initialization Flow**:
```python
1. Startup:
   - Initialize database tables (if not exist)
   - Load jobs.json file
   - Initialize sentence-transformer model
   - Generate embeddings for all jobs (cached)
   - Ready to serve requests

2. Shutdown:
   - Clean up resources
   - Close database connections
```

### 2. Database Configuration (`database.py`)

**Purpose**: SQLAlchemy setup and database connection management

**Key Components**:
- **Engine**: PostgreSQL connection engine with pooling
- **SessionLocal**: Database session factory
- **Base**: Declarative base for models
- **get_db()**: Dependency injection for database sessions

**Connection String**:
```python
postgresql://postgres:9596@localhost:5432/fyp-bridge-db
```

**Features**:
- Connection pooling (10 connections, max 20 overflow)
- Auto-reconnect on connection loss
- Session management with dependency injection

### 3. Database Models (`db_models.py`)

**Purpose**: SQLAlchemy ORM models for database tables

#### ResumeSubmission Model

```python
class ResumeSubmission(Base):
    __tablename__ = "resume_submissions"
    
    # Primary Key
    id = Column(Integer, primary_key=True, index=True)
    
    # User Information
    user_id = Column(Integer, index=True, nullable=True)
    name = Column(String, nullable=False)
    email = Column(String, index=True, nullable=False)
    
    # JSONB Columns (PostgreSQL-specific)
    resume_data = Column(JSONB, nullable=False)      # Stores resume info
    match_results = Column(JSONB, nullable=True)     # Stores match results
    
    # Timestamps
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
```

**Why JSONB?**:
- Efficient binary storage
- Indexable (GIN indexes)
- Queryable (can query JSON directly)
- Validated by PostgreSQL

### 4. Pydantic Models (`models.py`)

**Purpose**: Request/response validation and serialization

#### Request Models

**Education**:
```python
class Education(BaseModel):
    degree: str
    institution: str
    year: str
```

**Experience**:
```python
class Experience(BaseModel):
    title: str
    organization: str
    duration_months: int
    description: Optional[str] = None
```

**ResumeRequest**:
```python
class ResumeRequest(BaseModel):
    user_id: Optional[int] = None
    name: str
    email: str
    summary: str
    skills: List[str]
    education: List[Education]
    experience: List[Experience] = []
    certifications: Optional[List[str]] = []
    projects: Optional[List[str]] = []
    languages: Optional[List[str]] = []
    parsed_resume_text: Optional[str] = None
```

#### Response Models

**MatchBreakdown**: Detailed scoring breakdown
- `RequiredSkillsBreakdown`: 40% weight
- `ExperienceBreakdown`: 30% weight
- `PreferredSkillsBreakdown`: 20% weight
- `EducationBreakdown`: 8% weight
- `LogisticsBreakdown`: 2% weight

**JobMatch**: Individual job match result
- Rank, job_id, title, organization
- Eligibility percentage
- Cosine similarity score
- Detailed breakdown
- Salary range, location

**MatchResponse**: Complete response
- User information
- Top 3 matches
- Total jobs analyzed
- Processing time

### 5. Matching Algorithm (`matcher.py`)

**Purpose**: Core matching logic using embeddings and scoring

#### ResumeJobMatcher Class

**Initialization**:
```python
matcher = ResumeJobMatcher(model_name='all-MiniLM-L6-v2')
# Loads sentence-transformer model
# Model generates 384-dimensional vectors
```

**Key Methods**:

1. **load_jobs()**: 
   - Takes list of jobs
   - Prepares job text (title + description + skills)
   - Generates embeddings in batch
   - Caches embeddings for performance

2. **calculate_cosine_similarity()**:
   - Prepares resume text
   - Generates resume embedding
   - Calculates cosine similarity with all job embeddings
   - Returns similarity scores array

3. **calculate_weighted_scores()**:
   - Calculates 5 component scores
   - Applies weights
   - Returns MatchBreakdown object

4. **match_resume_to_jobs()**:
   - Orchestrates entire matching process
   - Returns top N matches sorted by eligibility

### 6. Utility Functions (`utils.py`)

**Purpose**: Helper functions for scoring and data processing

#### Skill Normalization

**normalize_skill()**: 
- Converts to lowercase
- Removes suffixes (.js, .net)
- Handles variations (React.js = React = ReactJS)
- Maps abbreviations (ML = Machine Learning)

**match_skills()**:
- Normalizes candidate and job skills
- Finds exact matches
- Finds partial matches (word-level)
- Returns matched and missing skills

#### Scoring Functions

**calculate_required_skills_score()**:
```python
score = (matched_skills / total_required_skills) * 100
```

**calculate_experience_score()**:
```python
if min_exp <= candidate_years <= max_exp:
    return 100.0
elif candidate_years < min_exp:
    gap = min_exp - candidate_years
    score = max(0, 100 - (gap * 20))  # -20% per year short
else:
    gap = candidate_years - max_exp
    score = max(50, 100 - (gap * 10))  # -10% per year over
```

**calculate_education_score()**:
- Exact match: 100%
- Higher degree: 100%
- Same level, different field: 70%
- Lower degree: 40%
- No match: 0%

**calculate_logistics_score()**:
- Remote jobs: 100%
- Location match: 100% (assumed acceptable)

**get_candidate_experience_years()**:
- Sums all experience durations
- Converts months to years
- Handles missing/invalid data

---

## 🎨 Frontend Architecture

### 1. Home Page (`page.js`)

**Route**: `/`

**Purpose**: Main entry point with resume form

**Components**:
- Header with title and description
- ResumeForm component
- Link to history page

**Features**:
- Gradient background
- Responsive design
- Professional styling

### 2. Resume Form Component (`components/ResumeForm.js`)

**Purpose**: Reusable form for creating and editing resumes

**Props**:
- `initialData`: Pre-fill form (for editing)
- `onSubmit`: Custom submit handler (for editing)
- `isEditMode`: Boolean flag for edit mode

**State Management**:
```javascript
formData = {
  name, email, summary,
  skills: [],
  education: [{degree, institution, year}],
  experience: [{title, organization, duration_months, description}],
  certifications: [],
  projects: []
}
```

**Key Features**:
- Dynamic add/remove fields
- Real-time validation
- Skill tags with add/remove
- Loading states
- Error handling

**Form Sections**:
1. Personal Information (name, email, summary)
2. Skills (dynamic list with tags)
3. Education (multiple entries)
4. Experience (multiple entries)
5. Certifications (optional)
6. Projects (optional)

**Submit Flow**:
```javascript
1. Validate required fields
2. Prepare data structure
3. POST to /api/match-resume
4. Store email in localStorage
5. Store results in sessionStorage
6. Navigate to /results
```

### 3. Results Page (`results/page.js`)

**Route**: `/results`

**Purpose**: Display job match results

**Data Source**: `sessionStorage.getItem('matchResult')`

**Features**:
- Top 3 job matches
- Eligibility percentage (large display)
- Cosine similarity score
- Detailed breakdown for each match:
  - Required Skills (matched/missing)
  - Experience alignment
  - Preferred Skills
  - Education match
  - Logistics score
- Score contribution breakdown
- Color-coded scores (green/yellow/red)
- Progress bars for visual representation

**Navigation**:
- Back to form
- View history

### 4. History Page (`history/page.js`)

**Route**: `/history`

**Purpose**: View and manage submission history

**Features**:
- Email search
- List all submissions for email
- Display submission metadata:
  - Name, email, ID
  - Creation date
  - Skills preview
  - Match status
- Actions per submission:
  - View Results
  - Edit
  - Recalculate
  - Delete

**API Calls**:
- `GET /api/submissions/email/{email}` - Fetch submissions
- `DELETE /api/submissions/{id}` - Delete submission
- `POST /api/submissions/{id}/recalculate` - Recalculate

### 5. Edit Page (`edit/[id]/page.js`)

**Route**: `/edit/[id]`

**Purpose**: Edit existing submission

**Flow**:
```javascript
1. Load submission from API or sessionStorage
2. Pre-fill ResumeForm with data
3. User edits form
4. Submit → PUT /api/submissions/{id}?recalculate=true
5. Navigate to results page
```

**Features**:
- Pre-filled form
- Update button (instead of "Find Matches")
- Automatic recalculation
- Error handling

---

## 🗄️ Database Design

### Schema

```sql
CREATE TABLE resume_submissions (
    id SERIAL PRIMARY KEY,
    user_id INTEGER,
    name VARCHAR NOT NULL,
    email VARCHAR NOT NULL,
    resume_data JSONB NOT NULL,
    match_results JSONB,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);
```

### Indexes

```sql
CREATE INDEX idx_resume_submissions_email ON resume_submissions(email);
CREATE INDEX idx_resume_submissions_user_id ON resume_submissions(user_id);
```

### JSONB Structure

**resume_data** (JSONB):
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "summary": "...",
  "skills": ["Python", "React"],
  "education": [{"degree": "BS CS", "institution": "University", "year": "2024"}],
  "experience": [{"title": "Developer", "organization": "Company", "duration_months": 12}],
  "certifications": ["AWS"],
  "projects": ["Project description"]
}
```

**match_results** (JSONB):
```json
{
  "user_id": 1234,
  "user_name": "John Doe",
  "top_matches": [...],
  "total_jobs_analyzed": 50,
  "processing_time_ms": 234
}
```

---

## 📡 API Documentation

### Base URL
```
http://localhost:8000
```

### Endpoints

#### 1. Match Resume
```http
POST /api/match-resume
Content-Type: application/json

Body: ResumeRequest
Query: ?save_to_db=true (default: true)

Response: MatchResponse
```

**Example Request**:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "summary": "Software engineer...",
  "skills": ["Python", "React"],
  "education": [{"degree": "BS CS", "institution": "University", "year": "2024"}],
  "experience": [{"title": "Developer", "organization": "Company", "duration_months": 12}]
}
```

#### 2. Get All Submissions
```http
GET /api/submissions?skip=0&limit=100&email=user@example.com

Response: List[Submission]
```

#### 3. Get Submission by ID
```http
GET /api/submissions/{id}

Response: Submission
```

#### 4. Update Submission
```http
PUT /api/submissions/{id}?recalculate=true

Body: ResumeRequest
Response: Submission (with updated match_results)
```

#### 5. Recalculate Matches
```http
POST /api/submissions/{id}/recalculate

Response: MatchResponse
```

#### 6. Delete Submission
```http
DELETE /api/submissions/{id}

Response: {"message": "Submission {id} deleted successfully"}
```

#### 7. Get Submissions by Email
```http
GET /api/submissions/email/{email}

Response: List[Submission]
```

#### 8. Health Check
```http
GET /health

Response: {"status": "healthy", "jobs_loaded": 50}
```

---

## 🔄 Complete Data Flow

### Scenario 1: New Resume Submission

```
1. USER ACTION
   User fills form on frontend
   ↓
2. FRONTEND
   - Validates form data
   - Prepares JSON payload
   - POST request to /api/match-resume
   ↓
3. BACKEND RECEIVES
   - FastAPI validates with Pydantic (ResumeRequest)
   - Auto-generates user_id if missing
   ↓
4. MATCHING PROCESS
   a. Prepare resume text (summary + skills + experience + projects)
   b. Generate embedding using sentence-transformer
   c. Calculate cosine similarity with all job embeddings
   d. For each job:
      - Calculate required skills score (40%)
      - Calculate experience score (30%)
      - Calculate preferred skills score (20%)
      - Calculate education score (8%)
      - Calculate logistics score (2%)
      - Sum weighted scores = eligibility percentage
   e. Sort by eligibility
   f. Return top 3 matches
   ↓
5. DATABASE SAVE
   - Create ResumeSubmission record
   - Store resume_data (JSONB)
   - Store match_results (JSONB)
   - Set timestamps
   ↓
6. RESPONSE
   - Return MatchResponse to frontend
   ↓
7. FRONTEND DISPLAY
   - Store in sessionStorage
   - Navigate to /results
   - Display matches with breakdowns
```

### Scenario 2: View History

```
1. USER ACTION
   User enters email on /history page
   ↓
2. FRONTEND
   - GET /api/submissions/email/{email}
   ↓
3. BACKEND
   - Query database: SELECT * FROM resume_submissions WHERE email = ?
   - Order by created_at DESC
   - Return list
   ↓
4. FRONTEND DISPLAY
   - Show all submissions
   - Display metadata
   - Show action buttons
```

### Scenario 3: Edit Submission

```
1. USER ACTION
   User clicks "Edit" on history page
   ↓
2. FRONTEND
   - Store submission in sessionStorage
   - Navigate to /edit/{id}
   ↓
3. FRONTEND LOADS
   - GET /api/submissions/{id} (or use sessionStorage)
   - Pre-fill ResumeForm
   ↓
4. USER EDITS
   - Modifies form fields
   - Clicks "Update & Recalculate"
   ↓
5. FRONTEND
   - PUT /api/submissions/{id}?recalculate=true
   - Send updated ResumeRequest
   ↓
6. BACKEND
   - Load submission from database
   - Update fields
   - Recalculate matches (same process as new submission)
   - Update match_results in database
   - Return updated submission
   ↓
7. FRONTEND
   - Navigate to /results
   - Display new matches
```

### Scenario 4: Recalculate Matches

```
1. USER ACTION
   User clicks "Recalculate" on history page
   ↓
2. FRONTEND
   - POST /api/submissions/{id}/recalculate
   ↓
3. BACKEND
   - Load submission from database
   - Get resume_data
   - Run matching algorithm (same as new submission)
   - Update match_results in database
   - Return MatchResponse
   ↓
4. FRONTEND
   - Store in sessionStorage
   - Navigate to /results
   - Display updated matches
```

---

## ✨ Features

### Core Features

1. **AI-Powered Matching**
   - Semantic similarity using vector embeddings
   - Multi-factor weighted scoring
   - Top 3 job recommendations

2. **Data Persistence**
   - PostgreSQL database
   - JSONB storage for flexibility
   - Automatic timestamps

3. **User Management**
   - View submission history
   - Edit existing submissions
   - Recalculate matches
   - Delete submissions

4. **Professional UI**
   - Modern, responsive design
   - Color-coded scores
   - Progress bars
   - Smooth navigation

### Scoring Algorithm

**Weight Distribution**:
- Required Skills: 40%
- Experience: 30%
- Preferred Skills: 20%
- Education: 8%
- Logistics: 2%

**Final Score Calculation**:
```python
eligibility_score = (
    required_skills_score * 0.40 +
    experience_score * 0.30 +
    preferred_skills_score * 0.20 +
    education_score * 0.08 +
    logistics_score * 0.02
)
```

### Edge Case Handling

- Empty experience (fresh graduates)
- Missing education
- Skill variations (React.js = React)
- Overqualified/underqualified candidates
- None/null values
- Empty arrays

---

## 🚀 Setup Instructions

### Prerequisites

- Python 3.8+
- Node.js 18+
- PostgreSQL (running)
- pip and npm installed

### Backend Setup

1. **Navigate to backend directory**:
```bash
cd backend-bridge
```

2. **Create virtual environment** (recommended):
```bash
python -m venv venv
# Windows
venv\Scripts\activate
# Mac/Linux
source venv/bin/activate
```

3. **Install dependencies**:
```bash
pip install -r requirements.txt
```

4. **Create PostgreSQL database**:
```sql
CREATE DATABASE "fyp-bridge-db";
```

5. **Verify connection string** in `database.py`:
```python
DATABASE_URL = "postgresql://postgres:9596@localhost:5432/fyp-bridge-db"
```

6. **Start backend server**:
```bash
python main.py
```

**First startup takes 30-60 seconds** (model download and embedding generation)

### Frontend Setup

1. **Navigate to frontend directory**:
```bash
cd frontend-bridge/frontend-bridge-fyp
```

2. **Install dependencies**:
```bash
npm install
```

3. **Start development server**:
```bash
npm run dev
```

4. **Open browser**:
```
http://localhost:3000
```

### Verification

1. **Backend health check**:
```
http://localhost:8000/health
```
Should return: `{"status": "healthy", "jobs_loaded": 50}`

2. **Backend API docs**:
```
http://localhost:8000/docs
```

3. **Frontend**:
```
http://localhost:3000
```

---

## 📖 Usage Guide

### Creating a New Submission

1. Go to home page (`/`)
2. Fill out the resume form
3. Add skills, education, experience
4. Click "Find My Job Matches"
5. View results on results page

### Viewing History

1. Go to history page (`/history`)
2. Enter your email address
3. Click "Search"
4. View all your submissions

### Editing a Submission

1. Go to history page
2. Find the submission
3. Click "Edit"
4. Modify the form
5. Click "Update & Recalculate Matches"
6. View updated results

### Recalculating Matches

1. Go to history page
2. Find the submission
3. Click "Recalculate"
4. View updated results

### Deleting a Submission

1. Go to history page
2. Find the submission
3. Click "Delete"
4. Confirm deletion

---

## 🔍 Key Libraries Explained

### Backend Libraries

**FastAPI**:
- Modern, fast web framework
- Automatic API documentation
- Type hints and validation
- Async support

**SQLAlchemy**:
- ORM (Object-Relational Mapping)
- Database abstraction layer
- Session management
- Query builder

**sentence-transformers**:
- Pre-trained models for embeddings
- Converts text to numerical vectors
- Semantic understanding

**scikit-learn**:
- Cosine similarity calculation
- Machine learning utilities

**Pydantic**:
- Data validation
- Type checking
- Automatic serialization

### Frontend Libraries

**Next.js**:
- React framework
- Server-side rendering
- File-based routing
- API routes

**React**:
- Component-based UI
- State management
- Virtual DOM

**Tailwind CSS**:
- Utility-first CSS
- Responsive design
- Custom styling

---

## 📊 Performance Optimizations

1. **Cached Embeddings**: Job embeddings generated once at startup
2. **Batch Processing**: Embeddings generated in batches
3. **Connection Pooling**: Database connections reused
4. **Indexed Queries**: Email and user_id indexed
5. **JSONB Storage**: Efficient binary JSON storage

---

## 🎓 Presentation Points

### Key Highlights

1. **AI-Powered**: Uses state-of-the-art ML models
2. **Scalable**: Handles 50+ jobs efficiently
3. **User-Friendly**: Professional, intuitive interface
4. **Data-Driven**: PostgreSQL with JSONB
5. **Complete CRUD**: Full data management
6. **Production-Ready**: Error handling, validation, logging

### Technical Achievements

- Vector embeddings for semantic matching
- Multi-factor weighted scoring
- PostgreSQL JSONB integration
- RESTful API design
- Responsive frontend
- Real-time processing

---

## 📝 Notes

- First backend startup downloads ML model (~90MB)
- Embeddings cached for performance
- Database tables created automatically
- All submissions saved to database
- Email used for history lookup

---

## 🎉 Conclusion

This is a complete, production-ready resume-job matching system with:
- ✅ AI-powered matching
- ✅ Full database integration
- ✅ Professional frontend
- ✅ Complete CRUD operations
- ✅ User history management
- ✅ Edit and recalculate features

**Ready for presentation!** 🚀

