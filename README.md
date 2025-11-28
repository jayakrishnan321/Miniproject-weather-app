# 🌤️ Weather App

A full-stack weather application built with React and Node.js that allows users to search for weather information by city name and maintain a search history.

## ✨ Features

- 🔍 **Weather Search** - Search for current weather conditions by city name
- 📊 **Detailed Weather Info** - View temperature, weather description, wind speed, and humidity
- 📝 **Search History** - Automatically saves all successful searches to MongoDB
- 🗑️ **History Management** - View and delete previous searches
- 🎨 **Modern UI** - Beautiful, responsive design built with Tailwind CSS
- 🚀 **Fast & Efficient** - Optimized performance with React 19

## 🛠️ Tech Stack

### Frontend
- **React 19.1.0** - Modern UI library
- **React Router DOM 7.6.3** - Client-side routing
- **Axios 1.11.0** - HTTP client for API requests
- **Tailwind CSS 3.4.17** - Utility-first CSS framework

### Backend
- **Node.js** - Runtime environment
- **Express 5.1.0** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose 8.16.5** - MongoDB object modeling
- **CORS 2.8.5** - Cross-origin resource sharing

### External APIs
- **OpenWeatherMap API** - Weather data provider

## 📁 Project Structure

```
weather-app/
├── backend/
│   ├── models/
│   │   └── Recentsearch.js      # MongoDB schema for search history
│   ├── route/
│   │   └── Recentroute.js       # API routes for search history
│   ├── server.js                 # Express server setup
│   ├── package.json
│   └── .env                      # Environment variables (create this)
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Home.js           # Main search page
│   │   │   ├── History.js        # Search history page
│   │   │   └── WeatherCard.js   # Weather display component
│   │   ├── api.js                # Axios configuration
│   │   ├── App.js                # Main app component with routing
│   │   ├── index.js              # React entry point
│   │   └── index.css             # Global styles
│   ├── public/
│   ├── package.json
│   └── .env                      # Environment variables (create this)
└── README.md
```



### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/weather-app.git
   cd weather-app
   ```

2. **Setup Backend**
   ```bash
   cd backend
   npm install
   ```
   
  
   

3. **Setup Frontend**
   ```bash
   cd ../frontend
   npm install
   ```
   
   Create a `.env` file in the `frontend` directory:
   ```env
   REACT_APP_API_KEY=your_openweathermap_api_key
   REACT_APP_API_URL=http://localhost:5000/api
   ```

### Running the Application

1. **Start the Backend Server**
   ```bash
   cd backend
   npm start
   ```
   The server will run on `http://localhost:5000`

2. **Start the Frontend (in a new terminal)**
   ```bash
   cd frontend
   npm start
   ```
   The app will open in your browser at `http://localhost:3000`

## 📖 Usage

1. **Search for Weather**
   - Enter a city name in the search box on the home page
   - Click "Search" to fetch weather information
   - Weather details will be displayed in a card below the search bar

2. **View History**
   - Click the "History" button at the bottom of the home page
   - View all your previous searches sorted by most recent
   - Each entry shows the city name and search timestamp

3. **Delete History**
   - Navigate to the History page
   - Click "Delete" on any search entry to remove it from your history

## 🔌 API Endpoints

### `POST /api/weather`
Save a new search to the database.

**Request Body:**
```json
{
  "city": "London",
  "time": "2024-01-15T10:30:00.000Z"
}
```

**Response:**
```json
{
  "message": "Search saved"
}
```


```

### `DELETE /api/weather/:id`
Delete a specific search from history.

**Response:**
```json
{
  "message": "Search deleted"
}
```

## 🔐 Environment Variables

### Backend (.env)
```env
MONGO_URI=your_mongodb_connection_string
PORT=5000
```

### Frontend (.env)
```env
REACT_APP_API_KEY=your_openweathermap_api_key
REACT_APP_API_URL=http://localhost:5000/api
```

## 🏗️ Building for Production

**Frontend:**
```bash
cd frontend
npm run build
```

This creates an optimized production build in the `frontend/build` directory.

## 🐛 Troubleshooting

### Common Issues

**MongoDB Connection Error:**
- Ensure MongoDB is running (if using local installation)
- Verify your `MONGO_URI` in the backend `.env` file is correct
- Check network connectivity if using MongoDB Atlas

**Weather API Not Working:**
- Verify your OpenWeatherMap API key is correct
- Check if you've exceeded the API rate limit (free tier: 60 calls/minute)
- Ensure the API key is set in the frontend `.env` file

**CORS Errors:**
- Make sure the backend server is running
- Verify `REACT_APP_API_URL` in frontend `.env` matches your backend URL

**Port Already in Use:**
- Change the `PORT` in backend `.env` file
- Update `REACT_APP_API_URL` in frontend `.env` to match
