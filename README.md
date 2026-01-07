# Entity SEO Checker

A multi-LLM Entity-Based SEO Checker that analyzes your brand's visibility across AI search engines like ChatGPT, Claude, Perplexity, Gemini, and Microsoft Copilot.

![Entity SEO Checker](https://via.placeholder.com/800x400/1a1a2e/00d4ff?text=Entity+SEO+Checker)

## Features

- **Multi-LLM Analysis**: Check visibility across 5 major AI search engines
- **Comprehensive Scoring**: Overall, category, and per-LLM visibility scores
- **Leadership Tracking**: Monitor how your executives appear in AI searches
- **Keyword Monitoring**: Track your target keywords across AI platforms
- **Export Options**: PDF and CSV export for reports
- **Strategy Request Form**: Built-in lead capture for AI search strategy consultations
- **Visual Dashboard**: Beautiful scoring dashboard with recommendations

## Quick Start

### Prerequisites

- Node.js 16+ installed
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/entity-seo-checker.git
cd entity-seo-checker
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm start
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser

## Deployment Options

### Option 1: Vercel (Recommended - Free & Easy)

1. Push your code to GitHub
2. Go to [vercel.com](https://vercel.com) and sign in with GitHub
3. Click "New Project" and import your repository
4. Click "Deploy" - that's it!

Your app will be live at `https://your-project-name.vercel.app`

### Option 2: Netlify (Free)

1. Push your code to GitHub
2. Go to [netlify.com](https://netlify.com) and sign in with GitHub
3. Click "New site from Git"
4. Select your repository
5. Build settings:
   - Build command: `npm run build`
   - Publish directory: `build`
6. Click "Deploy site"

### Option 3: GitHub Pages (Free)

1. Install gh-pages:
```bash
npm install --save-dev gh-pages
```

2. Add to package.json:
```json
{
  "homepage": "https://YOUR_USERNAME.github.io/entity-seo-checker",
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build"
  }
}
```

3. Deploy:
```bash
npm run deploy
```

## Configuration

### API Setup

The app uses Claude's API with web search. For the API calls to work in production, you'll need to set up a backend proxy or use Anthropic's API directly with proper authentication.

**For testing**: The app will work in the Claude.ai artifact environment where API calls are handled automatically.

**For production**: You'll need to:

1. Create a backend API endpoint that proxies requests to Anthropic
2. Update the fetch URLs in `EntitySEOChecker.js` to point to your backend

Example backend setup (Node.js/Express):

```javascript
const express = require('express');
const Anthropic = require('@anthropic-ai/sdk');

const app = express();
const anthropic = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY });

app.post('/api/analyze', async (req, res) => {
  const response = await anthropic.messages.create({
    model: 'claude-sonnet-4-20250514',
    max_tokens: 1500,
    // ... rest of the request
  });
  res.json(response);
});
```

### Google Sheets Integration (Strategy Form)

To send strategy requests to Google Sheets:

1. Create a Google Sheet
2. Go to Extensions > Apps Script
3. Add this code:

```javascript
function doPost(e) {
  const sheet = SpreadsheetApp.getActiveSpreadsheet().getActiveSheet();
  const data = JSON.parse(e.postData.contents);
  
  sheet.appendRow([
    new Date(),
    data.name,
    data.email,
    data.phone,
    data.company,
    data.website,
    data.goals,
    data.budget,
    data.timeline,
    data.currentChallenges,
    data.competitors,
    JSON.stringify(data.scores)
  ]);
  
  return ContentService.createTextOutput(JSON.stringify({success: true}))
    .setMimeType(ContentService.MimeType.JSON);
}
```

4. Deploy as Web App (Execute as: Me, Access: Anyone)
5. Update the `submitStrategyRequest` function in the app with your Web App URL

## Project Structure

```
entity-seo-checker/
├── public/
│   └── index.html
├── src/
│   ├── App.js
│   ├── EntitySEOChecker.js    # Main component
│   ├── index.css
│   └── index.js
├── .gitignore
├── package.json
└── README.md
```

## Customization

### Branding

Update colors in `EntitySEOChecker.js`:
- Primary: `#00d4ff` (cyan)
- Secondary: `#7c3aed` (purple)
- Background: `#0a0a0f` to `#1a1a2e` gradient

### Add/Remove LLMs

Edit the `llmOptions` array in `EntitySEOChecker.js`:

```javascript
const llmOptions = [
  { id: 'claude', name: 'Claude (Anthropic)', icon: '🟣', color: '#7c3aed' },
  // Add or remove options here
];
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

MIT License - feel free to use for your own projects!

## Built By

[Abstrakt Marketing Group](https://abstraktmg.com) - SEO, Web Development & Paid Ads

---

**Need help with AI Search Optimization?** Use the "Request AI Strategy" button in the app to get started!
