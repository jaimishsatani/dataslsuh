# 🧠 DataSlush - AI Talent Matcher Frontend

A modern, responsive React frontend for the DataSlush AI-powered talent recommendation system. This application provides an intuitive interface for finding the perfect creative talent matches using advanced AI algorithms.

## ✨ Features

- **🎯 AI-Powered Matching**: Advanced algorithms analyze skills, experience, and personality
- **⚡ Lightning Fast**: Instant results with optimized vector search
- **🎨 Beautiful UI**: Modern, responsive design with smooth animations
- **🔍 Smart Filtering**: Filter by location, score, rate, and job type
- **📊 Detailed Analytics**: Comprehensive match statistics and scoring
- **⚖️ Weighted Scoring**: Customizable matching weights for different criteria
- **📱 Mobile Responsive**: Works perfectly on all devices
- **🎭 Sample Jobs**: Quick-start with predefined job descriptions

## 🚀 Quick Start

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Backend server running (see backend setup)

### Installation

1. **Clone the repository**:
```bash
git clone <repository-url>
cd dslush-main
```

2. **Install dependencies**:
```bash
npm install
```

3. **Start the development server**:
```bash
npm start
```

4. **Open your browser**:
Navigate to `http://localhost:3000`

## 🏗️ Project Structure

```
src/
├── components/          # React components
│   ├── Header.jsx      # Navigation header
│   ├── Hero.jsx        # Landing page hero section
│   ├── JobDescriptionForm.jsx  # Job input form
│   ├── TalentCard.jsx  # Individual talent display
│   ├── RecommendationsList.jsx # Results list with filters
│   └── Footer.jsx      # Page footer
├── services/           # API services
│   └── api.js         # Backend communication
├── utils/             # Utility functions
│   └── cn.js          # Class name utilities
├── App.jsx            # Main application component
├── index.js           # Application entry point
└── index.css          # Global styles
```

## 🎨 Design System

### Colors
- **Primary**: Blue gradient (`#3B82F6` to `#1D4ED8`)
- **Secondary**: Gray scale (`#F8FAFC` to `#0F172A`)
- **Success**: Green (`#10B981`)
- **Warning**: Yellow (`#F59E0B`)
- **Error**: Red (`#EF4444`)

### Components
- **Cards**: Clean, elevated design with subtle shadows
- **Buttons**: Consistent styling with hover effects
- **Forms**: Accessible input fields with focus states
- **Badges**: Color-coded tags for different data types

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
REACT_APP_API_URL=http://localhost:8000
```

### Backend Integration

The frontend communicates with the FastAPI backend through the following endpoints:

- `POST /recommend/` - Basic recommendation
- `POST /recommend/weighted` - Weighted recommendation

## 📱 Usage

### 1. Enter Job Description
- Use the text area to describe your job requirements
- Include skills, experience, location preferences, and budget
- Or select from predefined sample jobs

### 2. Configure Settings
- Choose the number of recommendations (5-20)
- Enable weighted scoring for fine-tuned matching
- Adjust weights for bio, skills, software, and location

### 3. Get Results
- View ranked talent matches with detailed profiles
- Filter and sort results by various criteria
- Expand cards to see full talent information

### 4. Analyze Matches
- Review match scores and statistics
- Compare different candidates
- Export or save results for later

## 🛠️ Development

### Available Scripts

```bash
npm start          # Start development server
npm run build      # Build for production
npm test           # Run tests
npm run eject      # Eject from Create React App
```

### Code Style

- **ESLint**: Configured for React best practices
- **Prettier**: Automatic code formatting
- **Components**: Functional components with hooks
- **Styling**: Tailwind CSS with custom components

### Adding New Features

1. **Components**: Create in `src/components/`
2. **Services**: Add API calls in `src/services/`
3. **Styles**: Use Tailwind classes or add to `src/index.css`
4. **Utils**: Place helper functions in `src/utils/`

## 🧪 Testing

```bash
# Run all tests
npm test

# Run tests in watch mode
npm test -- --watch

# Generate coverage report
npm test -- --coverage
```

## 📦 Build & Deploy

### Production Build

```bash
npm run build
```

This creates a `build/` folder with optimized production files.

### Deployment Options

1. **Netlify**: Drag and drop the `build/` folder
2. **Vercel**: Connect your repository for automatic deployment
3. **AWS S3**: Upload build files to S3 bucket
4. **Docker**: Use the provided Dockerfile

### Docker Deployment

```bash
# Build Docker image
docker build -t dataslush-frontend .

# Run container
docker run -p 3000:3000 dataslush-frontend
```

## 🔗 API Integration

The frontend integrates with the DataSlush backend API:

### Request Format
```javascript
// Basic recommendation
{
  "job_description": "string",
  "top_k": 10
}

// Weighted recommendation
{
  "job_description": "string",
  "top_k": 10,
  "weights": {
    "bio": 0.5,
    "skills": 0.2,
    "software": 0.2,
    "location": 0.1
  }
}
```

### Response Format
```javascript
{
  "strategy": "basic|weighted",
  "top_k": 10,
  "weights": {...}, // Only for weighted
  "results": [
    {
      "First Name": "string",
      "Last Name": "string",
      "Profile Description": "string",
      "score": 0.85,
      // ... other talent fields
    }
  ]
}
```

## 🎯 Sample Jobs

The application includes three predefined job descriptions:

1. **Video Editor - Entertainment/Lifestyle**
   - Adobe Premiere Pro experience
   - Entertainment/Lifestyle content
   - $2500/month budget

2. **Producer/Video Editor - Education/Food**
   - TikTok expertise
   - New York location preferred
   - $100-150/hour budget

3. **Chief Operations Officer - Productivity**
   - Strategy & Consulting background
   - Educational content focus
   - No budget limitation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **FastAPI**: Backend framework
- **React**: Frontend framework
- **Tailwind CSS**: Styling framework
- **Lucide React**: Icon library
- **Framer Motion**: Animation library
- **ChromaDB**: Vector database
- **Sentence Transformers**: Embedding models

## 📞 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the backend documentation

---

**Built with ❤️ for DataSlush** 