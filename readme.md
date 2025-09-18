# 🎫 Simple Ticketing Tool

A modern, responsive ticketing system built with HTML, CSS, and JavaScript. Perfect for small teams, support desks, or personal project management.

## 🌟 Features

- **📝 Ticket Creation**: Create tickets with title, description, priority, and assignee
- **🎯 Priority System**: Low, Medium, High priority levels with color coding
- **📊 Status Tracking**: Open → In Progress → Closed workflow
- **🔍 Filtering**: Filter tickets by status (All, Open, In Progress, Closed)
- **📈 Dashboard Stats**: Real-time statistics for all ticket states
- **💾 Local Storage**: Data persists in browser (no server required)
- **📱 Responsive Design**: Works perfectly on mobile and desktop
- **♿ Accessible**: Screen reader friendly with proper ARIA labels
- **🎨 Modern UI**: Beautiful gradient design with smooth animations

## 🚀 Live Demo

[View Live App](https://your-ticketing-app.netlify.app) *(Replace with your actual Netlify URL)*

## 📷 Screenshots

### Desktop View
![Desktop Screenshot](https://via.placeholder.com/800x600/667eea/ffffff?text=Desktop+View)

### Mobile View
![Mobile Screenshot](https://via.placeholder.com/400x800/667eea/ffffff?text=Mobile+View)

## 🛠️ Installation & Setup

### Option 1: Download & Run Locally
1. Download or clone this repository
2. Open `index.html` in your web browser
3. Start creating tickets!

### Option 2: Deploy to Netlify
1. Fork this repository to your GitHub account
2. Connect your GitHub to [Netlify](https://netlify.com)
3. Deploy automatically from GitHub
4. Get your custom URL instantly!

### Option 3: Deploy to Vercel
1. Import this repository to [Vercel](https://vercel.com)
2. Deploy with one click
3. Custom domain ready!

## 🎯 How to Use

### Creating Tickets
1. Fill out the **Create New Ticket** form on the left
2. Add a descriptive title and detailed description
3. Select priority level (Low/Medium/High)
4. Assign to a team member (optional)
5. Click **Create Ticket**

### Managing Tickets
- **View All Tickets**: See all tickets in the main panel
- **Filter by Status**: Use filter buttons (All, Open, In Progress, Closed)
- **Change Status**: Click any ticket to cycle through statuses
- **Track Progress**: Monitor statistics in the dashboard cards

### Status Workflow
```
Open → In Progress → Closed → Open (cycles)
```

## 🏗️ Project Structure

```
ticketing-app/
├── index.html          # Main application file
├── README.md           # This file
├── netlify.toml        # Netlify configuration
├── .gitignore         # Git ignore rules
└── package.json        # Project metadata (optional)
```

## 🔧 Configuration

### Netlify Configuration
The app includes a `netlify.toml` file with optimized settings:
- Security headers
- Cache control
- SPA routing support

### Browser Compatibility
- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+
- ✅ Mobile browsers

## 🎨 Customization

### Colors
The app uses CSS custom properties. Update these in the `<style>` section:

```css
:root {
  --primary-color: #4f46e5;
  --secondary-color: #7c3aed;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --danger-color: #ef4444;
}
```

### Priority Levels
Add or modify priority levels in the JavaScript:

```javascript
// In the HTML select options
<option value="urgent">Urgent</option>

// In the CSS
.priority-urgent { border-left: 4px solid #dc2626; }
```

## 📊 Data Storage

The app uses browser `localStorage` to persist data:
- **Tickets**: Stored as JSON array
- **Counter**: Auto-incrementing ticket ID counter
- **No Server Required**: Everything runs client-side

### Data Structure
```javascript
{
  id: "TKT-0001",
  title: "Sample ticket",
  description: "Ticket description",
  priority: "medium",
  assignee: "John Doe",
  status: "open",
  createdAt: "2024-01-01T10:00:00.000Z",
  updatedAt: "2024-01-01T10:00:00.000Z"
}
```

## 🔒 Security Features

- **Input Sanitization**: XSS protection on user inputs
- **Length Limits**: Prevents overly long inputs
- **Error Handling**: Graceful fallbacks for storage errors
- **CSP Ready**: Compatible with Content Security Policy

## 🚀 Future Enhancements

### Planned Features
- [ ] **Export Data**: CSV/JSON export functionality
- [ ] **Import Data**: Bulk ticket import
- [ ] **Comments**: Add comments to tickets
- [ ] **Due Dates**: Set and track due dates
- [ ] **Categories**: Organize tickets by category
- [ ] **Search**: Full-text search across tickets
- [ ] **Attachments**: File upload support
- [ ] **Email Notifications**: Send updates via email
- [ ] **User Authentication**: Multi-user support
- [ ] **API Integration**: Connect to external systems

### Advanced Features
- [ ] **PWA Support**: Install as mobile app
- [ ] **Dark Mode**: Toggle dark/light themes
- [ ] **Keyboard Shortcuts**: Power user features
- [ ] **Bulk Actions**: Select and modify multiple tickets
- [ ] **Custom Fields