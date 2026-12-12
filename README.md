# Python For and While Loops Using Iris Dataset

## Project Description
This project demonstrates the use of Python `for` and `while` loops for basic data analysis using the Iris Flower Dataset. The project is implemented using Google Colab and Pandas.

## Dataset Details
- **Dataset Name:** Iris Flower Dataset
- **Source:** UCI Machine Learning Repository
- **Dataset Link:** https://archive.ics.uci.edu/dataset/53/iris
- **Total Records:** 150
- **Total Columns:** 5

### Dataset Columns
1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width
5. Species

## Technologies Used
- Python
- Google Colab
- Pandas
- Matplotlib

## Tasks Performed

### 1. Python Loops
- Created simple examples using for loops.
- Created examples using while loops.
- Calculated the sum of numbers using loops.

### 2. Dataset Analysis
Used loops to calculate:
- Total sepal length.
- Total number of flowers.
- Maximum sepal length.

### 3. Pandas Comparison
Compared loop calculations with Pandas functions:
- `sum()`
- `count()`
- `max()`

### 4. Manual Verification
Checked the calculations manually using the first three rows of the dataset.

### 5. Data Visualization
Created two charts:
- Bar Chart – Average sepal length of different Iris species.
- Line Chart – Sepal length of the first 20 flower samples.

## Sample Python Code

```python
total = 0

for value in df["sepal_length"]:
    total += value

print("Total Sepal Length:", total)
```

## Results
- Successfully loaded the Iris dataset.
- Practiced Python for and while loops.
- Calculated total, count and maximum values.
- Verified results using Pandas.
- Created bar and line charts for visualization.

## Conclusion
This project helped me understand Python loops and their applications in data analysis. I also learned how to use Pandas for calculations and Matplotlib for data visualization.

## How to Run
1. Open Google Colab.
2. Upload the `.ipynb` notebook.
3. Run all the cells in order.
4. View the calculations and charts.

## Author
Python Data Analysis Practice Project
