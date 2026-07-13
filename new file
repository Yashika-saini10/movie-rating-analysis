# Import pandas
import pandas as pd

# Load dataset
df = pd.read_csv("../data/movie_ratings.csv")

# Display first 5 rows
print("First Five Records")
print(df.head())

# Dataset information
print("\nDataset Information")
print(df.info())

# Missing values
print("\nMissing Values")
print(df.isnull().sum())

# Average Rating
print("\nAverage Rating")
print(df["Rating"].mean())

# Highest Rated Movie
print("\nHighest Rated Movie")
print(df.loc[df["Rating"].idxmax()])

# Genre Count
print("\nMovies by Genre")
print(df["Genre"].value_counts())

# Movies Released Each Year
print("\nMovies by Year")
print(df["Year"].value_counts().sort_index())
import pandas as pd
import matplotlib.pyplot as plt

# Load dataset
df = pd.read_csv("../data/movie_ratings.csv")

# ---------------------------
# Genre Distribution
# ---------------------------
plt.figure(figsize=(7,4))
df["Genre"].value_counts().plot(kind="bar")
plt.title("Movies by Genre")
plt.xlabel("Genre")
plt.ylabel("Count")
plt.tight_layout()
plt.savefig("../images/genre_distribution.png")
plt.show()

# ---------------------------
# Rating Distribution
# ---------------------------
plt.figure(figsize=(6,4))
plt.hist(df["Rating"], bins=10)
plt.title("Movie Ratings Distribution")
plt.xlabel("Rating")
plt.ylabel("Number of Movies")
plt.tight_layout()
plt.savefig("../images/ratings_distribution.png")
plt.show()

# ---------------------------
# Top 10 Rated Movies
# ---------------------------
top_movies = df.sort_values(by="Rating", ascending=False).head(10)

plt.figure(figsize=(8,5))
plt.bar(top_movies["Movie"], top_movies["Rating"])
plt.title("Top 10 Rated Movies")
plt.xlabel("Movie")
plt.ylabel("Rating")
plt.xticks(rotation=45)
plt.tight_layout()
plt.savefig("../images/top_movies.png")
plt.show()

# ---------------------------
# Movies Released by Year
# ---------------------------
year_data = df["Year"].value_counts().sort_index()

plt.figure(figsize=(8,5))
year_data.plot(kind="line", marker="o")
plt.title("Movies Released by Year")
plt.xlabel("Year")
plt.ylabel("Number of Movies")
plt.tight_layout()
plt.savefig("../images/yearly_releases.png")
plt.show()
