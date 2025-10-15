# GHL CRM - GoHighLevel-Style Customer Relationship Management System

A modern, full-featured CRM built with React.js and Vite, designed to provide comprehensive customer relationship management capabilities with a clean, intuitive interface.

![GHL CRM Dashboard](https://via.placeholder.com/800x400/3b82f6/ffffff?text=GHL+CRM+Dashboard)

## 🚀 Features

### 📊 Dashboard
- Real-time analytics and metrics
- Revenue tracking and goal monitoring
- Lead conversion insights
- Activity summaries

### 💬 Conversations
- Multi-client conversation management
- Real-time messaging interface
- Client switching with loading states
- Infinite scroll with pagination
- Search and filter capabilities

### 📅 Calendar Management
- Weekly, monthly, and daily views
- Drag-and-drop appointment scheduling
- Time slot management (8 AM - 5 PM)
- Multiple calendar support
- Appointment conflict prevention

### 👥 Contact Management
- Comprehensive contact profiles
- Lead tracking and scoring
- Contact activity history
- Custom tags and categorization

### 🎯 Opportunities
- Sales pipeline management
- Deal tracking and forecasting
- Stage-based workflow
- Revenue projections

### 📈 Analytics & Reporting
- Custom report generation
- Performance metrics
- Visual data representations
- Export capabilities

## 🛠 Tech Stack

- **Frontend**: React 18, Vite
- **Styling**: CSS3 with modern design patterns
- **Icons**: Lucide React
- **State Management**: React Hooks
- **Build Tool**: Vite
- **Development**: Hot Module Replacement (HMR)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- [Node.js](https://nodejs.org/) (v16.0 or higher)
- [npm](https://www.npmjs.com/) (v7.0 or higher) or [yarn](https://yarnpkg.com/)
- [Git](https://git-scm.com/)

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/ghl-crm.git
cd ghl-crm
```

### 2. Install Dependencies

Using npm:
```bash
npm install
```

Using yarn:
```bash
yarn install
```

### 3. Start Development Server

Using npm:
```bash
npm run dev
```

Using yarn:
```bash
yarn dev
```

### 4. Open in Browser

Navigate to `http://localhost:5173` to view the application.

## 📁 Project Structure

```
ghl-crm/
├── public/
│   ├── vite.svg
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Calendar.jsx
│   │   ├── Calendar.css
│   │   ├── Conversations.jsx
│   │   ├── Conversations.css
│   │   ├── Contacts.jsx
│   │   ├── Contacts.css
│   │   ├── Dashboard.jsx
│   │   ├── Dashboard.css
│   │   ├── Loading.jsx
│   │   ├── Loading.css
│   │   ├── Opportunities.jsx
│   │   ├── Opportunities.css
│   │   ├── Sidebar.jsx
│   │   └── Sidebar.css
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── package.json
├── vite.config.js
└── README.md
```

## 🎯 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint (if configured)

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
VITE_API_URL=your_api_endpoint
VITE_APP_TITLE=GHL CRM
VITE_APP_VERSION=1.0.0
```

### Vite Configuration

The project uses Vite for fast development and building. Configuration can be found in `vite.config.js`:

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  server: {
    port: 5173,
    host: true
  }
})
```

## 📱 Usage Guide

### Getting Started
1. **Dashboard**: View key metrics and recent activities
2. **Conversations**: Manage client communications across multiple businesses
3. **Calendar**: Schedule and manage appointments
4. **Contacts**: Maintain comprehensive contact database
5. **Opportunities**: Track sales pipeline and deals

### Key Features

#### Conversations Module
- Switch between different client businesses
- Real-time conversation updates
- Infinite scroll for message history
- Advanced search and filtering

#### Calendar Module
- Create appointments with drag-and-drop
- View daily, weekly, or monthly schedules
- Automatic conflict detection
- Time zone support

#### Contact Management
- Add, edit, and organize contacts
- Track interaction history
- Set follow-up reminders
- Custom field support

## 🎨 Customization

### Theming
The application uses CSS custom properties for easy theming:

```css
:root {
  --primary-color: #3b82f6;
  --secondary-color: #64748b;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --error-color: #ef4444;
}
```

### Adding New Components
1. Create component file in `src/components/`
2. Create corresponding CSS file
3. Import and use in `App.jsx`
4. Add routing if needed

## 🚀 Deployment

### Build for Production

```bash
npm run build
```

This creates a `dist` folder with optimized production files.

### Deploy to Vercel

```bash
npm install -g vercel
vercel --prod
```

### Deploy to Netlify

```bash
npm run build
# Upload dist folder to Netlify
```

### Deploy to GitHub Pages

```bash
npm install --save-dev gh-pages
npm run build
npm run deploy
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit changes (`git commit -m 'Add amazing feature'`)
4. Push to branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow existing code style and conventions
- Write meaningful commit messages
- Test your changes thoroughly
- Update documentation as needed

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🐛 Issue Reporting

Found a bug or have a suggestion? Please create an issue:

1. Go to [Issues](https://github.com/yourusername/ghl-crm/issues)
2. Click "New Issue"
3. Provide detailed description and steps to reproduce

## 🙏 Acknowledgments

- Inspired by GoHighLevel CRM interface
- Built with modern React best practices
- Uses Vite for optimal development experience

## 📞 Support

For support and questions:
- 📧 Email: support@ghl-crm.com
- 💬 Discord: [Join our community](https://discord.gg/ghl-crm)
- 📖 Documentation: [Full docs](https://docs.ghl-crm.com)

---

**Made with ❤️ by the GHL CRM Team**
