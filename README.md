# Chatbot Designer Frontend

A modern React-based frontend application for designing and managing chatbot templates and bulk messaging functionality. This application provides an intuitive interface for creating templates, managing template pages, configuring template options, and sending bulk messages.

## Features

- **Bulk Messages**: Send messages in bulk with CSV file support
- **Templates Management**: Create, view, and manage chatbot templates
- **Template Pages**: Manage individual pages within templates
- **Template Options**: Configure various options and settings for templates
- **Modern UI**: Built with Material-UI and React Bootstrap for a responsive and user-friendly interface
- **WhatsApp Integration**: Designed with WhatsApp green color scheme for seamless integration

## Tech Stack

- **React 18.2.0** - UI library
- **Vite 5.2.0** - Build tool and development server
- **Material-UI (MUI) 5.15.14** - Component library
- **React Bootstrap 2.10.2** - Additional UI components
- **React Router DOM 6.22.3** - Client-side routing
- **Axios 1.6.8** - HTTP client for API requests

## Prerequisites

- Node.js (version 14 or higher recommended)
- npm or yarn package manager

## Installation

1. Clone the repository:
```bash
git clone https://github.com/jaggerjack61/ChatbotDesigner.git
cd ChatbotDesigner
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the root directory and configure the API URL:
```env
VITE_API_URL=http://localhost:3000/api
```
Replace the URL with your actual backend API URL.

## Available Scripts

- `npm run dev` - Start the development server
- `npm run build` - Build the application for production
- `npm run preview` - Preview the production build locally
- `npm run lint` - Run ESLint to check for code quality issues

## Project Structure

```
ChatbotDesigner/
├── public/
│   ├── logo.png          # Application logo
│   └── vite.svg          # Vite logo
├── src/
│   ├── assets/           # Static assets
│   ├── components/       # React components
│   │   ├── BulkMessages.jsx
│   │   ├── Login.jsx
│   │   ├── NavigationBar.jsx
│   │   ├── SPA.jsx
│   │   ├── TemplateOptions.jsx
│   │   ├── TemplatePages.jsx
│   │   └── Templates.jsx
│   ├── config.jsx        # Configuration file
│   ├── App.jsx           # Main application component
│   └── main.jsx          # Application entry point
├── index.html            # HTML template
├── package.json          # Project dependencies and scripts
├── vite.config.js        # Vite configuration
└── README.md             # This file
```

## Configuration

The application requires an environment variable `VITE_API_URL` to be set. This should point to your backend API endpoint. Create a `.env` file in the root directory:

```env
VITE_API_URL=your-api-url-here
```

## Development

1. Start the development server:
```bash
npm run dev
```

2. Open your browser and navigate to `http://localhost:5173` (or the port shown in the terminal)

3. The application will hot-reload automatically when you make changes to the source files.

## Building for Production

To create a production build:

```bash
npm run build
```

The build output will be in the `dist/` directory, ready to be deployed to any static hosting service.

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is private and proprietary.

## Support

For issues, questions, or contributions, please contact the development team or open an issue in the repository.
