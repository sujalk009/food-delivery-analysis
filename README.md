# 🍔 Food Delivery Data Analysis Hackathon

## 📌 Project Overview

This project analyzes food delivery data by combining three different data sources:
- **orders.csv** - 10,000 order transactions
- **users.json** - 3,000 user records
- **restaurants.sql** - 500 restaurant details

The Jupyter Notebook performs complete data integration and answers all 25 hackathon questions.

## 🚀 Quick Start Guide

### 1. Download the Files
Make sure you have all these files in the same folder:
- `food_delivery_analysis.ipynb` (the main notebook)
- `orders.csv`
- `users.json`
- `restaurants.sql`

### 2. Install Required Libraries
Open your terminal/command prompt and run:
```bash
pip install pandas numpy jupyter
```

### 3. Run the Notebook
```bash
# Navigate to your project folder
cd /path/to/your/folder

# Start Jupyter Notebook
jupyter notebook
```

This will open Jupyter in your web browser. Click on `food_delivery_analysis.ipynb` to open it.

### 4. Execute All Cells
In Jupyter Notebook:
- Click **"Kernel"** → **"Restart & Run All"**
- Wait for all cells to complete
- Check that all answers are generated

## 📊 What This Notebook Does

### Data Loading & Merging
✅ Loads CSV data using pandas  
✅ Parses JSON file  
✅ Extracts data from SQL INSERT statements  
✅ Performs LEFT JOIN operations  
✅ Creates final merged dataset  

### Analysis & Questions
The notebook answers all 25 questions including:
- Multiple choice questions (Q1-Q10)
- Numerical answer questions (Q11-Q16)
- Fill-in-the-blank questions (Q17-Q25)

### Outputs
📄 `final_food_delivery_dataset.csv` - Complete merged dataset  
📊 All question answers with explanations  
📈 Summary statistics  

## 🔗 Uploading to GitHub

### Method 1: GitHub Website (Easiest)
1. Go to https://github.com and login
2. Click "+" → "New repository"
3. Name it `food-delivery-analysis`
4. Make it **PUBLIC**
5. Click "Upload files" and drag all your files
6. Copy the repository URL to submit

### Method 2: Git Command Line
```bash
# Initialize repository
git init
git add .
git commit -m "Initial commit"

# Connect to GitHub (create repo on GitHub first!)
git remote add origin https://github.com/YOUR_USERNAME/food-delivery-analysis.git
git branch -M main
git push -u origin main
```

## 📋 Submission Checklist

Before submitting, make sure:
- [ ] Repository is PUBLIC
- [ ] All data files are uploaded
- [ ] Notebook runs without errors
- [ ] All answers are visible
- [ ] Repository link is accessible

## 🎯 Key Insights from Analysis

The notebook reveals:
- Which city generates the most revenue from Gold members
- Most profitable cuisine types
- User spending patterns
- Restaurant performance by ratings
- Seasonal revenue trends
- Membership impact on order behavior

## 📚 Technologies Used

- **Python 3.x**
- **Pandas** - Data manipulation
- **NumPy** - Numerical operations
- **JSON** - JSON file parsing
- **Regular Expressions** - SQL parsing

## 💡 Need Help?

If you encounter any issues:
1. Make sure all data files are in the same folder
2. Check that all libraries are installed
3. Try restarting the Jupyter kernel
4. Read the detailed instructions in the notebook

## 📧 Support

For questions about:
- **The code:** Check comments in the notebook
- **GitHub upload:** See the detailed guide in the notebook
- **Answers:** All answers are calculated with explanations

---

**Good luck with your hackathon! 🎉**

*Remember to make your repository PUBLIC before submitting the link!*
