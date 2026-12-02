# Eye Disease Dataset Validation

Assignment for the **Machine Learning** course (Universitas Udayana): cleaning and validating a multi-label eye disease image dataset (uveitis, cataract, pterygium, normal; 3,534 images) before model training.

## What it does
- Reads the label file and checks each row with Boolean expressions
- Groups rows with `if–elif–else` rules: unlabeled, normal, single disease, multiple diseases, and conflicting labels (normal plus a disease)
- Uses loops, `break`/`continue` and list comprehensions to count and filter rows
- Produces a cleaned list ready for training

**Tech:** Python, pandas, Jupyter Notebook

The label file `_classes_cleaned.xlsx` and images are not included.
