# Cleaning Dirty Business Data

[![R](https://img.shields.io/badge/R-276DC3?style=flat&logo=r&logoColor=white)](https://www.r-project.org/)
[![tidyverse](https://img.shields.io/badge/tidyverse-1A162D?style=flat&logo=tidyverse&logoColor=white)](https://www.tidyverse.org/)

A comprehensive R-based data cleaning project focused on transforming messy, real-world business datasets into structured, analysis-ready formats. This repository demonstrates various data wrangling techniques for common data quality issues found in business environments.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Datasets](#datasets)
- [Data Cleaning Solutions](#data-cleaning-solutions)
- [Installation](#installation)
- [Usage](#usage)
- [Key Techniques](#key-techniques)
- [Results](#results)
- [Contributing](#contributing)
- [Acknowledgments](#acknowledgments)
- [License](#license)

## 🎯 Overview

This project tackles common data quality challenges encountered in business analytics:

- **Badly structured tables** with merged headers and irregular layouts
- **Merged cells** containing multiple data points
- **Inconsistent formatting** across rows and columns
- **Missing values** and incomplete records
- **Jumbled customer details** requiring parsing and normalization
- **Lumped data** needing separation into distinct fields

The solutions demonstrate professional data cleaning workflows using R's tidyverse ecosystem, with a focus on reproducibility and best practices.

## 📁 Project Structure

```
Cleaning_dirty_business_data/
│
├── raw_data/                      # Original uncleaned datasets
│   ├── Badly-Structured-Sales-Data-2.xlsx
│   ├── Badly-Structured-Sales-Data-3.xlsx
│   ├── Invoices-with-Merged-Categories-and-Merged-Amounts.xlsx
│   ├── Jumbled-up-Customers-Details.xlsx
│   └── Medicine-Data-with-lumped-Quantity-and-Measure.xlsx
│
├── cleaned_data/                  # Output cleaned datasets
│   ├── Cleaned_Badly-Structured-Sales-Data-1.xlsx
│   ├── Cleaned_Badly-Structured-Sales-Data-2.xlsx
│   └── Cleaned_Invoices_with_Merged_Data.xlsx
│
├── solutions_Rfiles/              # R scripts for data cleaning
│   ├── Clean_Bad-Sales-Data1.R
│   ├── Clean_Bad-Sales-Data2.R
│   ├── Clean_Invoices_with_Merged_Data.R
│   └── EDA_Bad-Sales-Data1_postclean.R
│
├── src/                           # Custom R functions
│   └── gghisto.R                  # Histogram visualization function
│
├── LICENSE
└── README.md
```

## 📊 Datasets

### 1. Badly Structured Sales Data (1-3)
**Problem:** Data organized with segment and shipping types as merged column headers, totals mixed with data rows, and irregular table structure.

**Challenge:** Extract meaningful sales transactions from wide-format tables with nested headers.

### 2. Invoices with Merged Categories and Amounts
**Problem:** Multiple categories and amounts combined within single cells.

**Challenge:** Parse and separate merged data while maintaining referential integrity.

### 3. Jumbled Customer Details
**Problem:** Customer information scattered across inconsistent formats and positions.

**Challenge:** Standardize and normalize customer records into a consistent schema.

### 4. Medicine Data with Lumped Quantity and Measure
**Problem:** Quantity and unit of measure combined in single fields (e.g., "500mg", "2 tablets").

**Challenge:** Separate numeric values from measurement units while preserving data accuracy.

## 🔧 Data Cleaning Solutions

### Sales Data 1 - Wide to Long Transformation
**Script:** [Clean_Bad-Sales-Data1.R](solutions_Rfiles/Clean_Bad-Sales-Data1.R)

**Techniques Used:**
- Removing totals and aggregated rows
- Dynamic column renaming
- Pivoting from wide to long format
- Type conversion and validation
- Multi-segment data consolidation

**Key Operations:**
```r
# Pivot from wide to long format
pivot_longer(cols = c(First, Same, Second, Standard), 
             names_to = "Shipping", 
             values_to = "Sales")
```

### Sales Data 2 - Header Restructuring
**Script:** [Clean_Bad-Sales-Data2.R](solutions_Rfiles/Clean_Bad-Sales-Data2.R)

**Techniques Used:**
- Custom row range reading
- Header preservation and mapping
- Segment-based subsetting
- Date handling
- Row binding with consistent schemas

### Invoices with Merged Data
**Script:** [Clean_Invoices_with_Merged_Data.R](solutions_Rfiles/Clean_Invoices_with_Merged_Data.R)

**Techniques Used:**
- String parsing and separation
- Data denormalization
- Category extraction
- Amount validation

### Exploratory Data Analysis
**Script:** [EDA_Bad-Sales-Data1_postclean.R](solutions_Rfiles/EDA_Bad-Sales-Data1_postclean.R)

Post-cleaning validation and visualization including:
- Distribution analysis by segment and shipping method
- Statistical summaries
- Histogram generation using custom `gghisto()` function
- Boxplot comparisons with log transformations

## 🚀 Installation

### Prerequisites

- R (≥ 4.0.0)
- RStudio (recommended)

### Required Packages

```r
install.packages(c(
  "tidyverse",    # Data manipulation and visualization
  "xlsx",         # Excel file I/O
  "lubridate"     # Date handling
))
```

### Clone Repository

```bash
git clone https://github.com/taustinn11/Cleaning_dirty_business_data.git
cd Cleaning_dirty_business_data
```

## 💻 Usage

### Running Individual Cleaning Scripts

```r
# Set working directory
setwd("path/to/Cleaning_dirty_business_data")

# Load required libraries
library(tidyverse)
library(xlsx)

# Run a cleaning script
source("solutions_Rfiles/Clean_Bad-Sales-Data1.R")
```

### Using the Custom Histogram Function

```r
# Load the function
source("src/gghisto.R")

# Generate histograms for all variables in a dataframe
plots <- gghisto(your_dataframe)

# View all plots
plots

# Access individual plot
plots$VariableName

# Modify a specific plot
plots$Sales + 
  geom_histogram(aes(fill = Segment), binwidth = 10)
```

### General Workflow

1. **Place raw data** in `raw_data/` directory
2. **Run appropriate cleaning script** from `solutions_Rfiles/`
3. **Cleaned output** saved automatically to `cleaned_data/`
4. **Perform EDA** using visualization scripts
5. **Iterate** as needed for additional cleaning

## 🔑 Key Techniques

| Technique | Use Case | Implementation |
|-----------|----------|----------------|
| `pivot_longer()` | Wide to long transformation | Restructuring multi-column headers |
| `select()` with `grep()` | Dynamic column selection | Removing total columns |
| `rename()` | Column standardization | Consistent naming conventions |
| `mutate()` | Type conversion | Ensuring proper data types |
| `drop_na()` | Missing value handling | Removing incomplete records |
| `filter()` with `str_detect()` | Pattern-based filtering | Excluding summary rows |
| `rbind()` | Vertical concatenation | Combining cleaned segments |
| Custom functions | Code reusability | Modular cleaning operations |

## 📈 Results

**Sample Output Structure (Cleaned Sales Data):**

| OrderID | Segment  | Shipping | Sales   |
|---------|----------|----------|---------|
| CA-2016-152156 | Consumer | First | 261.96 |
| CA-2016-138688 | Corporate | Same | 731.94 |
| US-2015-108966 | Home_Office | Standard | 14.62 |

**Data Quality Improvements:**
- ✅ Normalized table structure
- ✅ Removed redundant totals and aggregations
- ✅ Standardized data types
- ✅ Eliminated merged cells
- ✅ Consistent column naming
- ✅ Analysis-ready format

## 🤝 Contributing

Contributions, suggestions, and improvements are welcome! 

**Ways to contribute:**
- Propose alternative cleaning approaches
- Add solutions for remaining datasets
- Improve code efficiency
- Enhance documentation
- Report issues or bugs

**To contribute:**
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Commit your changes (`git commit -m 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Open a Pull Request

## 🙏 Acknowledgments

**Original Data Challenge:** Ahmed Oyelowo  
**Source:** [Dirty Data Samples for Practice](https://foresightbi.com.ng/microsoft-power-bi/dirty-data-samples-to-practice-on/)

This project was created as a personal learning exercise for practicing data cleaning and wrangling techniques with real-world messy datasets. Special thanks to Ahmed Oyelowo for curating and sharing these challenging datasets with the data community.

## 📄 License

This project is licensed under the terms specified in the [LICENSE](LICENSE) file.

---

**Note:** This is a practice project focused on developing data cleaning skills. The datasets are used for educational purposes only. For additional datasets and challenges, please visit the [original source](https://foresightbi.com.ng/microsoft-power-bi/dirty-data-samples-to-practice-on/).
