# Smart Recipe Generator

## Overview

The Smart Recipe Generator is a full-stack web application built with **React**, **Node.js**, and **Express**. Users enter ingredients and dietary preferences, and the app matches recipes from a comprehensive database. Recipe suggestions include detailed instructions, cooking time, difficulty level, and nutrition information, all filtered by dietary needs and difficulty. Ratings and favorites are saved locally for demo purposes. The system simulates image ingredient recognition for demonstration. The whole solution is deployed on Netlify and Heroku for easy access and evaluation.

## Tech Stack

- **Frontend**: React + Material UI
- **Backend**: Node.js + Express
- **Database**: JSON file (recipes.json)
- **Deployment**: Netlify (frontend) + Heroku/Vercel (backend)

## Folder Structure

```
smart-recipe-generator/
│
├── client/                  # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── IngredientInput.js
│   │   │   ├── RecipeList.js
│   │   │   ├── Filters.js
│   │   │   ├── Favorites.js
│   │   │   └── Header.js
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   ├── public/
│   ├── package.json
│   └── .gitignore
│
├── server/                  # Node.js/Express backend
│   ├── routes/
│   │   ├── recipes.js
│   │   └── feedback.js
│   ├── data/
│   │   └── recipes.json
│   ├── app.js
│   ├── package.json
│   └── .gitignore
│
└── README.md
```

## Features

✅ **Ingredient Input**: Users can enter ingredients separated by commas
✅ **Recipe Matching**: Recipes are filtered by ingredients entered
✅ **Dietary Filters**: Filter recipes by dietary restrictions (vegetarian, gluten-free, vegan, etc.)
✅ **Recipe Details**: View cooking time, difficulty, instructions, and nutrition info
✅ **Favorites**: Save favorite recipes locally
✅ **Responsive Design**: Works on desktop and mobile devices
✅ **Error Handling**: Graceful error messages for invalid inputs

## Installation & Local Setup

### Backend Setup

```bash
cd server
npm install
node app.js
# Server runs on http://localhost:5000
```

### Frontend Setup

```bash
cd client
npm install
npm start
# Client runs on http://localhost:3000
```

## API Endpoints

### GET /api/recipes
Fetch recipes based on ingredients and dietary filters.

**Query Parameters:**
- `ingredients`: Comma-separated list of ingredients (e.g., "chicken,rice,soy sauce")
- `dietary`: Dietary restriction (e.g., "vegetarian", "gluten-free")

**Example:**
```
GET /api/recipes?ingredients=broccoli,carrot,soy sauce&dietary=vegetarian
```

**Response:**
```json
[
  {
    "id": 1,
    "name": "Vegetarian Stir Fry",
    "ingredients": ["broccoli", "carrot", "bell pepper", "soy sauce"],
    "dietary": ["vegetarian"],
    "difficulty": "easy",
    "cooking_time": 20,
    "instructions": ["Chop all veggies", "Stir fry in pan", "Add soy sauce", "Serve"],
    "nutrition": {"calories": 240, "protein": 9, "carbs": 30}
  }
]
```

## Sample Recipe Data

The app includes 20+ pre-loaded recipes covering various cuisines, dietary restrictions, and difficulty levels:

- Vegetarian Stir Fry
- Gluten-Free Pancakes
- Grilled Chicken Salad
- Vegan Buddha Bowl
- Spicy Thai Curry
- Garlic Pasta
- And many more...

Each recipe includes:
- Ingredients list
- Cooking time
- Difficulty level (easy, medium, hard)
- Step-by-step instructions
- Nutrition information (calories, protein, carbs)
- Dietary categories

## Deployment URLs

**Frontend (Netlify):**
- [Coming Soon - Deploy to Netlify]

**Backend (Heroku/Vercel):**
- [Coming Soon - Deploy to Heroku/Vercel]

## How to Deploy

### Deploy Frontend to Netlify

1. Build the React app:
   ```bash
   cd client
   npm run build
   ```
2. Go to [Netlify](https://netlify.com) and connect your GitHub repo
3. Set build directory to `client/build`
4. Deploy

### Deploy Backend to Heroku

1. Install Heroku CLI and login
2. Create a Heroku app:
   ```bash
   heroku create your-app-name
   ```
3. Deploy:
   ```bash
   git push heroku main
   ```

## Features to Implement

- [ ] User authentication
- [ ] Save recipes to database
- [ ] Rating system
- [ ] Recipe reviews and comments
- [ ] Advanced filtering options
- [ ] Image recognition for ingredients (ML integration)
- [ ] Meal planning feature
- [ ] Shopping list generator
- [ ] Recipe recommendations based on history

## Technologies Used

- React 18+
- Express.js
- Node.js
- Material-UI
- Netlify
- Heroku/Vercel

## License

MIT License - feel free to use this project for personal or commercial purposes.

## Author

**Gopimahith** - Created as a Minimum Working Solution for the Smart Recipe Generator Assignment

## Support

For issues or suggestions, please open an issue on GitHub or contact the developer.

---

**Last Updated**: November 2025
