# CodeCraft - Hackathon Platform

A comprehensive hackathon platform built with HTML, CSS, and JavaScript that provides a complete solution for hosting coding competitions and hackathons.

## 🚀 Features

### Core Functionality
- **User Authentication** - Registration, login, and profile management
- **Hackathon Management** - Create, join, and participate in hackathons
- **Real-time Coding Arena** - Built-in code editor with live execution
- **Leaderboard System** - Live rankings and performance tracking
- **Team Collaboration** - Team creation, management, and collaboration tools
- **Company Portal** - Recruiter and company management interface
- **Admin Dashboard** - Comprehensive platform administration
- **Help Center** - Comprehensive FAQ and support system
- **About Page** - Company information and team details

### Performance & Optimization
- **Service Worker** - Offline functionality and caching
- **Lazy Loading** - Optimized image loading
- **Performance Monitoring** - Built-in performance tracking
- **Resource Optimization** - Preloading and caching strategies
- **Responsive Design** - Mobile-first approach with smooth animations

### Pages & Components
- **Landing Page** - Hero section, featured hackathons, and platform overview
- **Hackathon Listing** - Searchable and filterable hackathon directory
- **Hackathon Details** - Comprehensive hackathon information and registration
- **Coding Arena** - Integrated development environment with problem statements
- **User Dashboard** - Personal progress tracking and activity management
- **Leaderboard** - Global and category-specific rankings
- **Team Management** - Team creation, joining, and collaboration tools
- **Company Portal** - Challenge creation and talent management
- **Admin Panel** - Platform administration and analytics

## 🏗️ Project Structure

```
frontend/
├── public/
│   ├── index.html              # Landing page
│   ├── hackathons.html         # Hackathon listing
│   ├── hackathon-detail.html   # Hackathon details
│   ├── login.html             # User login
│   ├── register.html          # User registration
│   ├── dashboard.html         # User dashboard
│   ├── coding-arena.html      # Coding environment
│   ├── leaderboard.html       # Global leaderboard
│   ├── team.html             # Team management
│   ├── company.html          # Company portal
│   └── admin.html            # Admin dashboard
├── css/
│   ├── style.css             # Global styles and base components
│   └── components.css        # Component-specific styles
├── js/
│   ├── main.js              # Core application logic
│   ├── auth.js              # Authentication functionality
│   ├── api.js               # API client and data management
│   ├── arena.js             # Coding arena functionality
│   └── performance.js       # Performance optimizations
├── sw.js                    # Service Worker for offline functionality
└── assets/
    ├── logo.png             # Platform logo
    ├── banner.jpg           # Hero banner
    ├── user-avatar.png      # Default user avatar
    ├── icons/               # Platform icons
    └── [various images]     # Hackathon and user images
```

## 🎨 Design System

### Color Palette
- **Primary**: `#6366f1` (Indigo)
- **Secondary**: `#10b981` (Emerald)
- **Accent**: `#f59e0b` (Amber)
- **Success**: `#10b981` (Green)
- **Warning**: `#f59e0b` (Yellow)
- **Danger**: `#ef4444` (Red)

### Typography
- **Font Family**: Inter, system fonts
- **Scale**: Modular scale from 0.75rem to 3rem
- **Weights**: 400 (regular), 500 (medium), 600 (semibold), 700 (bold)

### Components
- **Buttons**: Primary, secondary, and variant styles
- **Cards**: Hackathon cards, user cards, stat cards
- **Forms**: Input fields, dropdowns, checkboxes
- **Navigation**: Header navigation with responsive design
- **Tables**: Leaderboard and data tables
- **Modals**: Overlay dialogs for forms and confirmations

## 🔧 Technical Implementation

### HTML Structure
- Semantic HTML5 elements for accessibility
- Proper form labeling and ARIA attributes
- Responsive meta tags and viewport configuration
- Clean, maintainable markup structure

### CSS Architecture
- CSS Custom Properties (variables) for theming
- Component-based styling approach
- Responsive design with mobile-first approach
- Modern CSS features (Grid, Flexbox, CSS Variables)

### JavaScript Functionality
- Modular JavaScript architecture
- Event-driven programming
- API client with mock responses
- Real-time features simulation
- Form validation and error handling

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for development)

### Installation
1. Clone or download the project
2. Navigate to the `frontend` directory
3. Open `public/index.html` in your web browser
4. Or serve the files using a local web server

### Development Server
```bash
# Using Python
python -m http.server 8000

# Using Node.js (with http-server)
npx http-server

# Using PHP
php -S localhost:8000
```

## 📱 Responsive Design

The platform is fully responsive and optimized for:
- **Desktop**: 1200px+ (Full feature set)
- **Tablet**: 768px - 1199px (Adapted layout)
- **Mobile**: 320px - 767px (Mobile-optimized)

## 🔐 Authentication

### Demo Credentials
- **Email**: `demo@codecraft.com`
- **Password**: `password`

### Features
- User registration and login
- Password strength validation
- Social login integration (UI ready)
- Session management
- Profile management

## 🏆 Hackathon System

### Hackathon Lifecycle
1. **Creation** - Companies create challenges
2. **Registration** - Users register for hackathons
3. **Participation** - Coding in the arena
4. **Submission** - Submit solutions
5. **Judging** - Automated and manual evaluation
6. **Results** - Leaderboard and prizes

### Challenge Types
- **AI/ML Challenges** - Machine learning problems
- **Web Development** - Full-stack applications
- **Mobile Development** - iOS/Android apps
- **Blockchain** - Smart contracts and DApps
- **Data Science** - Analytics and visualization

## 👥 Team Management

### Features
- Create and join teams
- Team member invitations
- Role management (Leader/Member)
- Team collaboration tools
- Team statistics and achievements

## 🏢 Company Portal

### Capabilities
- Challenge creation and management
- Participant recruitment
- Talent pool access
- Analytics and reporting
- Application review system

## 📊 Admin Dashboard

### Management Tools
- User management
- Hackathon oversight
- Platform analytics
- System health monitoring
- Content moderation

## 🔧 Customization

### Theming
The platform uses CSS custom properties for easy theming:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #10b981;
    /* ... other variables */
}
```

### Configuration
Key settings can be modified in the JavaScript files:
- API endpoints
- Default values
- Feature toggles
- Timeout settings

## 🧪 Testing

### Browser Compatibility
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

### Testing Checklist
- [ ] User registration and login
- [ ] Hackathon browsing and joining
- [ ] Code editor functionality
- [ ] Team management
- [ ] Responsive design
- [ ] Form validation

## 🚀 Deployment

### Static Hosting
The platform can be deployed to any static hosting service:
- **Netlify** - Drag and drop deployment
- **Vercel** - Git-based deployment
- **GitHub Pages** - Free hosting for public repos
- **AWS S3** - Scalable static hosting

### Production Considerations
- Replace mock API with real backend
- Implement proper authentication
- Add error monitoring
- Optimize images and assets
- Enable HTTPS
- Set up analytics

## 🤝 Contributing

### Development Guidelines
1. Follow the existing code structure
2. Use semantic HTML and accessible markup
3. Maintain consistent CSS naming conventions
4. Add comments for complex JavaScript logic
5. Test across different browsers and devices

### Code Style
- Use meaningful class names that describe purpose
- Follow BEM methodology for CSS
- Use const/let instead of var in JavaScript
- Prefer arrow functions for callbacks
- Use template literals for string concatenation

## 📄 License

This project is created for educational and demonstration purposes. Feel free to use and modify as needed for your projects.

## 🆘 Support

For questions or issues:
1. Check the browser console for errors
2. Verify all asset files are present
3. Ensure JavaScript is enabled
4. Try refreshing the page

## 🔮 Future Enhancements

### Planned Features
- Real-time collaboration in code editor
- Video calling integration for teams
- Advanced analytics and reporting
- Mobile app development
- Integration with popular IDEs
- Automated testing and CI/CD
- Blockchain-based rewards
- AI-powered code suggestions

---

**CodeCraft** - Building the future of competitive programming, one hackathon at a time! 🚀
