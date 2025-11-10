# Book Recommender System

A collaborative filtering-based book recommendation system with a Flask web application that suggests books based on user preferences and displays popular books.

## Project Overview

This project implements a book recommendation system using two approaches:
1. **Popularity-Based Recommender** - Displays top 50 most popular books based on ratings and votes
2. **Collaborative Filtering** - Recommends similar books based on user-item interactions using cosine similarity

The system is deployed as a web application where users can browse popular books and get personalized recommendations.

## Features

✨ **Top 50 Popular Books** - Browse the most popular books based on user ratings and number of votes
✨ **Personalized Recommendations** - Get 4 similar book recommendations based on your book selection
✨ **Interactive Web Interface** - Clean, responsive UI built with Bootstrap
✨ **Book Details** - View book covers, authors, ratings, and vote counts
✨ **Fast Predictions** - Pre-computed similarity scores for instant recommendations

## Dataset Description

The system uses three datasets:

### Books.csv
- `ISBN` - Unique book identifier
- `Book-Title` - Title of the book
- `Book-Author` - Author name
- `Year-Of-Publication` - Publication year
- `Publisher` - Publishing company
- `Image-URL-S/M/L` - Book cover images (Small, Medium, Large)

### Ratings.csv
- `User-ID` - Unique user identifier
- `ISBN` - Book identifier
- `Book-Rating` - Rating given by user (0-10 scale)

### Users.csv
- `User-ID` - Unique user identifier
- `Location` - User's location
- `Age` - User's age

## Project Structure

```
Book Recommender System/
│
├── app.py                              # Flask application
├── Book_Recommender_System_.ipynb      # Jupyter notebook with model development
├── requirements.txt                    # Python dependencies
├── Procfile                            # Deployment configuration
│
├── Data Files
│   ├── Books.csv                       # Book information dataset
│   ├── Ratings.csv                     # User ratings dataset
│   └── Users.csv                       # User information dataset
│
├── Model Files (Pickle)
│   ├── popular.pkl                     # Top 50 popular books dataframe
│   ├── pt.pkl                          # Pivot table (user-item matrix)
│   ├── books.pkl                       # Processed books dataframe
│   └── similarity_scores.pkl           # Cosine similarity matrix
│
└── templates/
    ├── index.html                      # Home page (popular books)
    └── recommend.html                  # Recommendation page
```

## Methodology

### 1. Data Collection and Preprocessing
- Loaded three datasets: Books, Ratings, and Users
- Merged datasets to create a comprehensive view
- Handled missing values and data inconsistencies
- Filtered data to focus on relevant books and active users

### 2. Popularity-Based Recommender
- Calculated number of ratings for each book
- Computed average ratings
- Filtered books with significant number of ratings (to avoid bias)
- Sorted by rating and vote count to identify top 50 books

### 3. Collaborative Filtering Recommender
- Created a user-item matrix (pivot table) with users as rows and books as columns
- Applied collaborative filtering using item-item similarity
- Computed cosine similarity between books based on user rating patterns
- Generated similarity scores matrix for fast lookups

### 4. Model Serialization
- Saved processed dataframes and similarity matrix as pickle files
- Enables fast loading without recomputing recommendations

### 5. Web Application Development
- Built Flask application with two main routes:
  - `/` - Displays top 50 popular books
  - `/recommend` - Provides personalized book recommendations
- Integrated Bootstrap for responsive design
- Implemented form-based book search for recommendations

## Technologies Used

- **Python 3.x**
- **Libraries:**
  - `numpy` - Numerical computations
  - `pandas` - Data manipulation and analysis
  - `flask` - Web framework
  - `pickle` - Model serialization
  - `scikit-learn` - Cosine similarity computation (during model building)
- **Frontend:**
  - HTML5
  - Bootstrap 3.3.7
  - CSS3
- **Deployment:**
  - Gunicorn - WSGI HTTP Server
  - Procfile - For Heroku deployment

## Installation and Setup

### Prerequisites
```bash
pip install flask numpy pandas gunicorn
```

### Running Locally

1. Clone the repository
```bash
cd "Book Recommender System"
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the Flask application
```bash
python app.py
```

4. Open your browser and navigate to
```
http://127.0.0.1:5000/
```

### Deployment

The application is ready for deployment on platforms like Heroku, Railway, or Render using the included `Procfile`.

For Heroku:
```bash
heroku create your-app-name
git push heroku main
```

## How It Works

### Popular Books Page
1. Displays top 50 books with highest ratings and vote counts
2. Shows book cover, title, author, number of votes, and average rating
3. Helps users discover trending and well-rated books

### Recommendation Page
1. User enters a book title they like
2. System finds the book in the pivot table
3. Retrieves pre-computed similarity scores
4. Returns top 4 most similar books
5. Displays recommendations with cover images and author names

### Similarity Calculation
The system uses **cosine similarity** to measure how similar two books are based on user rating patterns:
- Books rated similarly by the same users are considered similar
- Similarity score ranges from 0 (no similarity) to 1 (identical rating patterns)

## Key Insights

- Collaborative filtering captures user preferences effectively
- Pre-computing similarity scores significantly improves response time
- Combining popularity-based and collaborative filtering provides comprehensive recommendations
- User-item matrix approach scales well for moderate-sized datasets

## Use Cases

📚 **Online Bookstores** - Enhance user experience with personalized recommendations
📚 **Library Systems** - Help patrons discover new books based on their reading history
📚 **Reading Apps** - Suggest next reads to keep users engaged
📚 **Book Clubs** - Find books similar to group favorites
📚 **Educational Platforms** - Recommend academic books based on course materials

## Future Improvements

- Implement content-based filtering using book descriptions and genres
- Add hybrid recommendation combining multiple approaches
- Include user authentication for personalized history tracking
- Implement real-time rating updates
- Add search functionality with autocomplete
- Include book reviews and summaries
- Implement A/B testing for recommendation algorithms
- Add filtering options (genre, author, publication year)
- Integrate with external APIs (Google Books, Goodreads)
- Implement matrix factorization techniques (SVD, ALS)

## Model Performance Considerations

- **Cold Start Problem**: New books/users without ratings won't get recommendations
- **Scalability**: Similarity matrix grows with number of books
- **Sparsity**: User-item matrix is typically sparse (most users rate few books)

## API Endpoints

### GET `/`
Returns the home page with top 50 popular books

### GET `/recommend`
Returns the recommendation page with search form

### POST `/recommend_books`
- **Input**: `user_input` (book title)
- **Output**: 4 similar book recommendations with images and authors

## Screenshots

The application includes:
- Clean black background with green navigation bar
- Grid layout displaying book covers
- Responsive design for mobile and desktop
- Interactive search form for recommendations

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

## License

This project is open source and available for educational purposes.

## Acknowledgments

- Dataset source: Book-Crossing dataset
- Flask framework for web development
- Bootstrap for responsive UI design

---

**Note:** This is a demonstration project showcasing collaborative filtering and web application development. The recommendation quality depends on the dataset size and user rating patterns.
