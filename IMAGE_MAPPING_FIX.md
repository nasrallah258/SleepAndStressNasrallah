# Image Mapping Reference Guide

## How to Fix Image Mapping

The website currently assumes your JPEG files are numbered 1-18 in a specific order. If they're not matching, use this guide to fix it.

## Step 1: Identify What Each JPEG Shows

Open each JPEG file and write down what it shows:

1. **1.jpeg** shows: _________________________
2. **2.jpeg** shows: Q-Q plot (you mentioned this one!)
3. **3.jpeg** shows: _________________________
4. **4.jpeg** shows: _________________________
5. **5.jpeg** shows: _________________________
6. **6.jpeg** shows: _________________________
7. **7.jpeg** shows: _________________________
8. **8.jpeg** shows: _________________________
9. **9.jpeg** shows: _________________________
10. **10.jpeg** shows: _________________________
11. **11.jpeg** shows: _________________________
12. **12.jpeg** shows: _________________________
13. **13.jpeg** shows: _________________________
14. **14.jpeg** shows: _________________________
15. **15.jpeg** shows: _________________________
16. **16.jpeg** shows: _________________________
17. **17.jpeg** shows: _________________________
18. **18.jpeg** shows: _________________________

## Step 2: Match to Expected Content

Here's what each figure SHOULD show (from the Image_Placement_Guide):

- **Distributions**: Three histograms showing stress, anxiety, and sleep distributions
- **Gender Comparison**: Side-by-side boxplots comparing males vs females
- **Stress-Sleep Direct**: Scatterplot with blue regression line (negative slope going down-right)
- **Q-Q Direct Model**: Two panels - Normal Q-Q plot on left, residuals vs fitted on right
- **Path A (Stress→Anxiety)**: Scatterplot with positive slope (going up-right)
- **Q-Q Path A**: Two diagnostic panels for Path A model
- **Path B (Anxiety→Sleep)**: Scatterplot with negative slope, colored by gender
- **Q-Q Path B**: Two diagnostic panels for Path B model
- **Mediation Diagram**: Path diagram with boxes and arrows, showing β coefficients
- **Screen Time Distribution**: Right-skewed histogram
- **Screen-Sleep**: Scatterplot of screen time vs sleep
- **Chained Mediation**: Path diagram with X marks on non-significant paths
- **Bootstrap Distribution**: Histogram with confidence interval shading
- **Full Correlation Heatmap**: Large colored grid (correlation matrix)
- **Focal Correlation**: Smaller 4x4 correlation matrix
- **Scatterplot Matrix**: Grid of multiple small scatterplots
- **ML Predictions**: Two panels - predicted vs actual (Linear and Tree models)
- **Variable Importance**: Horizontal bar chart

## Step 3: Create Your Mapping Table

Once you know which JPEG number contains which plot, fill this out:

```
Distributions histogram = __.jpeg
Gender comparison = __.jpeg (you said this is NOT 2.jpeg)
Stress-Sleep scatter = __.jpeg
Q-Q direct model = 2.jpeg (seems like this is what you have here)
Path A scatter = __.jpeg
Q-Q Path A = __.jpeg
Path B scatter = __.jpeg
Q-Q Path B = __.jpeg
Mediation diagram = __.jpeg
Screen distribution = __.jpeg
Screen-Sleep scatter = __.jpeg
Chained mediation = __.jpeg
Bootstrap = __.jpeg
Full heatmap = __.jpeg
Focal heatmap = __.jpeg
Scatter matrix = __.jpeg
ML predictions = __.jpeg
Variable importance = __.jpeg
```

## Step 4: How to Fix the Website

### Option A: Rename Your JPEG Files (Easiest)

If you want to keep the website code as-is, just rename your JPEG files to match the expected order.

For example, if your gender comparison is currently in "5.jpeg" but should be "2.jpeg":
1. Rename the current 2.jpeg to something like "temp_qq.jpeg"
2. Rename 5.jpeg to 2.jpeg
3. Rename temp_qq.jpeg to 5.jpeg

### Option B: Edit the Website HTML (More Flexible)

Find and replace the image numbers in the website HTML file:

1. Open `research_website.html` in a text editor
2. Use Find & Replace (Ctrl+H):
   - Find: `src="2.jpeg"` (wrong file)
   - Replace: `src="X.jpeg"` (correct file number)
3. Repeat for each incorrect mapping

### Option C: I Can Help You!

Just tell me which JPEG number corresponds to which plot, and I'll update the website HTML automatically. For example:

"The distributions histogram is in 4.jpeg, gender comparison is in 7.jpeg, the stress-sleep scatter is in 1.jpeg..." etc.

Or even simpler - just tell me:
- What does 1.jpeg show?
- What does 2.jpeg show? (Q-Q plot, you said)
- What does 3.jpeg show?
... and so on for all 18 files.
