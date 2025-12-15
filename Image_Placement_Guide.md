# Image Placement Guide for Research Report

This guide lists all 18 image placeholders in the research report with their locations and what each figure should contain.

---

## **IMAGE 1: Distribution Histograms**
**Location:** Section 3.3 (Exploratory Data Analysis) - Descriptive Statistics subsection  
**Caption:** Distribution of Stress (T1), Anxiety (T2), and Sleep Quality (T3)  
**Description:** Three histograms with overlaid density curves showing the univariate distributions of stress, anxiety, and sleep. Each should show approximately symmetric distribution with moderate dispersion.

---

## **IMAGE 2: Gender Comparison Boxplots**
**Location:** Section 3.3 (Exploratory Data Analysis) - Descriptive Statistics subsection  
**Caption:** Sleep Quality and Stress Levels by Gender  
**Description:** Side-by-side boxplots comparing males and females on sleep quality and stress levels. Include jittered points showing individual observations. Should show minimal visual differences between genders.

---

## **IMAGE 3: Stress-Sleep Scatterplot with Regression**
**Location:** Section 3.4 (Direct Effect Model: Stress → Sleep)  
**Caption:** Scatterplot of Stress (T1) and Sleep Quality (T3) with Linear Regression Line and Loess Curve  
**Description:** Scatterplot with individual data points, blue linear regression line (negative slope), and red dashed loess curve demonstrating linearity. Shows clear negative relationship (r = -0.53, p < 0.001).

---

## **IMAGE 4: Residual Diagnostics for Direct Effect Model**
**Location:** Section 3.4 (Direct Effect Model: Stress → Sleep)  
**Caption:** Residual Diagnostics for Model 1 (Stress → Sleep): Q-Q Plot and Residuals vs. Fitted  
**Description:** Two-panel diagnostic plot. Left: Q-Q plot showing residuals approximating normal distribution. Right: Residuals-vs-fitted plot showing random scatter around zero line, confirming homoscedasticity.

---

## **IMAGE 5: Stress-Anxiety Scatterplot (Path A)**
**Location:** Section 3.5 (Simple Mediation: Anxiety as Mediator) - Path A subsection  
**Caption:** Path A: Stress (T1) → Anxiety (T2) Relationship  
**Description:** Scatterplot with fitted regression line showing positive association between stress and anxiety (β = 0.353, p < 0.001). Points should show moderate scatter around the regression line.

---

## **IMAGE 6: Residual Diagnostics for Path A Model**
**Location:** Section 3.5 (Simple Mediation: Anxiety as Mediator) - Path A subsection  
**Caption:** Residual Diagnostics for Model A (Stress → Anxiety)  
**Description:** Q-Q plot and residuals-vs-fitted plot verifying assumptions for the stress-anxiety model.

---

## **IMAGE 7: Anxiety-Sleep Scatterplot (Path B)**
**Location:** Section 3.5 (Simple Mediation: Anxiety as Mediator) - Path B subsection  
**Caption:** Path B: Anxiety (T2) → Sleep Quality (T3) Controlling for Stress  
**Description:** Scatterplot showing strong negative relationship between anxiety and sleep after controlling for stress (β = -0.526, p < 0.001). Color-coded by gender showing similar slopes for both groups.

---

## **IMAGE 8: Residual Diagnostics for Path B Model**
**Location:** Section 3.5 (Simple Mediation: Anxiety as Mediator) - Path B subsection  
**Caption:** Residual Diagnostics for Model B (Anxiety → Sleep | Stress)  
**Description:** Q-Q plot and residuals-vs-fitted plot confirming normality and homoscedasticity for the anxiety-sleep model controlling for stress.

---

## **IMAGE 9: Mediation Path Diagram**
**Location:** Section 3.5 (Simple Mediation: Anxiety as Mediator) - Interpretation subsection  
**Caption:** Simple Mediation Model: Anxiety Partially Mediates Stress-Sleep Relationship  
**Description:** Path diagram showing:
- Direct effect: Stress → Sleep (c' = -0.227, p < 0.001)
- Path A: Stress → Anxiety (a = 0.353, p < 0.001)
- Path B: Anxiety → Sleep (b = -0.526, p < 0.001)
- Indirect effect: a×b = -0.186 (45% mediation)
Include coefficient values and significance stars.

---

## **IMAGE 10: Screen Time Distribution Histogram**
**Location:** Section 3.6 (Chained Mediation: Anxiety → Screen Time → Sleep) - Preliminary Analysis subsection  
**Caption:** Distribution of Evening Screen Time (T2)  
**Description:** Histogram showing right-skewed distribution of evening screen hours (M = 1.93, SD = 1.05). Should show concentration of cases at lower hours with long right tail.

---

## **IMAGE 11: Screen Time-Sleep Scatterplot**
**Location:** Section 3.6 (Chained Mediation: Anxiety → Screen Time → Sleep) - Preliminary Analysis subsection  
**Caption:** Bivariate Relationship: Evening Screen Time (T2) and Sleep Quality (T3)  
**Description:** Scatterplot with regression line showing unadjusted negative correlation between screen time and sleep (r = -0.26, p = 0.001).

---

## **IMAGE 12: Chained Mediation Path Diagram**
**Location:** Section 3.6 (Chained Mediation: Anxiety → Screen Time → Sleep) - Interpretation subsection  
**Caption:** Chained Mediation Model: Stress → Anxiety → Screen Time → Sleep (**NOT SUPPORTED**)  
**Description:** Path diagram showing:
- Path a₁: Stress → Anxiety (β = 0.353, p < 0.001) ✓
- Path a₂: Anxiety → Screen Time (β = -0.153, p = 0.151) ✗
- Path b: Screen Time → Sleep (β = -0.069, p = 0.289) ✗
- Bootstrap CI: (-0.0022, 0.0182) includes zero
Mark non-significant paths with X or dashed lines.

---

## **IMAGE 13: Bootstrap Distribution Histogram**
**Location:** Section 3.6 (Chained Mediation: Anxiety → Screen Time → Sleep) - Interpretation subsection  
**Caption:** Bootstrap Distribution of Chained Indirect Effect (1,000 Replications)  
**Description:** Histogram of 1,000 bootstrap resampled indirect effect estimates (a₁ × a₂ × b). Distribution centered near zero with vertical lines marking BCa 95% CI bounds (-0.0022, 0.0182). Red dashed line at zero should be within the CI.

---

## **IMAGE 14: Correlation Heatmap (All Variables)**
**Location:** Section 3.3 (Exploratory Data Analysis) - Correlation Analysis subsection  
**Caption:** Correlation Heatmap of Study Variables  
**Description:** Color-coded matrix showing pairwise Spearman correlations among all numeric variables (stress, anxiety, screen time, sleep, age, physical activity, caffeine). Red = positive, blue = negative, intensity reflects strength. Numerical coefficients overlaid on each cell.

---

## **IMAGE 15: Correlation Heatmap (Focal Variables)**
**Location:** Section 3.6 (Chained Mediation) - Preliminary Analysis subsection  
**Caption:** Correlation Heatmap: Focal Variables in Chained Mediation  
**Description:** Focused 4×4 heatmap showing correlations among stress, anxiety, screen time, and sleep. Highlights key relationships in the hypothesized pathway.

---

## **IMAGE 16: Pairwise Scatterplot Matrix**
**Location:** Section 3.6 (Chained Mediation) - Preliminary Analysis subsection  
**Caption:** Pairwise Scatterplot Matrix: Stress, Anxiety, Screen Time, Sleep  
**Description:** Matrix of scatterplots for the four primary variables, providing comprehensive view of bivariate relationships. Diagonal should show histograms/density curves for each variable.

---

## **IMAGE 17: Machine Learning - Predicted vs. Actual Sleep**
**Location:** Section 3.9 (Machine Learning: Exploratory Predictive Modeling)  
**Caption:** Predicted vs. Actual Sleep Quality: Linear Regression and Decision Tree Models  
**Description:** Two scatterplots comparing predicted (y-axis) to actual (x-axis) sleep values for:
- Left panel: Linear regression (MAE = 0.892, R² = 0.44)
- Right panel: Decision tree (MAE = 0.915, R² = 0.42)
Red diagonal line indicates perfect prediction. Points' proximity to line reflects accuracy.

---

## **IMAGE 18: Variable Importance from Decision Tree**
**Location:** Section 3.9 (Machine Learning: Exploratory Predictive Modeling)  
**Caption:** Variable Importance in Decision Tree Model  
**Description:** Horizontal barplot ranking predictors by importance. Should show:
1. Stress (highest importance, ~40%)
2. Anxiety (~34%)
3. Screen Time (~20%)
4. Age, Gender, Physical Activity, Caffeine (lower importance, combined ~6%)

---

## **NOTES FOR WORD DOCUMENT INSERTION:**

1. **File Naming:** Name your image files as `Image_01.png`, `Image_02.png`, ..., `Image_18.png` for easy matching

2. **Placement:** Search for "**[INSERT IMAGE X HERE]**" in the Word document and replace with the corresponding image

3. **Formatting:** 
   - Set images to 5-6 inches wide (maintain aspect ratio)
   - Center-align all figures
   - Ensure captions are in italics below each image
   - Number figures consecutively (Figure 1, Figure 2, etc.)

4. **Resolution:** Use at least 300 DPI for publication quality

5. **Color Scheme:** Ensure consistent color palette across figures (e.g., blue for regression lines, red for loess curves, color-blind friendly palette for grouped data)

6. **Multi-Panel Figures:** 
   - Images 4, 6, 8: Two panels side-by-side (Q-Q plot left, residuals plot right)
   - Image 17: Two panels side-by-side (linear model left, tree model right)

---

**Total Images:** 18  
**Total Tables:** 20 (already embedded in markdown text)  
**Document Length:** ~17,000 words (~40-45 pages formatted)
