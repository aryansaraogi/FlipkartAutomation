# 🛒 Flipkart Automation

A **Selenium + TestNG** test automation project in Java that automates mobile phone search, filtering, sorting, and result validation on [Flipkart](https://www.flipkart.com/). Results are saved to an Excel file using Apache POI.

---

## 📁 Project Structure

```
FlipkartAutomation-main/
├── pom.xml                                        # Maven dependencies
├── testng.xml                                     # TestNG suite config
└── src/
    ├── main/java/
    │   ├── FlipkartAutomation/
    │   │   └── FlipkartAutomation.java            # Standalone runner (interactive CLI)
    │   ├── base/
    │   │   └── BaseTest.java                      # WebDriver setup & config loader
    │   └── pages/
    │       ├── FlipkartPage.java                  # Page Object: homepage & filters
    │       └── SearchPage.java                    # Page Object: search & alternate filters
    ├── main/resources/
    │   └── config.properties                      # Browser & URL config
    └── test/
        ├── java/
        │   ├── tests/
        │   │   └── FlipkartTest.java              # Main TestNG test class
        │   └── utils/
        │       └── ExcelUtils.java                # Read/write Excel test data
        └── resources/
            ├── config.properties                  # Test-scoped config (browser, url)
            ├── testdata.xlsx                      # Input: search keywords
            └── OutputResults.xlsx                 # Output: scraped top 5 results
```

---

## ✨ Features

- 🔍 **Search automation** — types a keyword and selects from the auto-suggest dropdown
- 💰 **Price filter** — applies a max price of ₹10,000 via dropdown
- 🤖 **OS filter** — attempts to filter by Android Pie (gracefully skipped if unavailable)
- 🔃 **Sort** — sorts results by "Newest First"
- 📋 **Top 5 scraping** — captures the name and price of the first 5 listed products
- ✅ **Assertion** — validates the first product's price is under ₹30,000
- 📊 **Excel I/O** — reads search keywords from `testdata.xlsx`; writes results to `OutputResults.xlsx`
- 🌐 **Multi-browser** — supports Chrome and Firefox via WebDriverManager

---

## 🚀 Getting Started

### Prerequisites

- Java 11+
- Maven 3.6+
- Chrome or Firefox browser installed
- No manual driver download needed — WebDriverManager handles it automatically

### Clone & Run

```bash
git clone <your-repo-url>
cd FlipkartAutomation-main

# Run the TestNG suite via Maven
mvn test
```

---

## ⚙️ Configuration

Edit `src/test/resources/config.properties` to set your browser and target URL:

```properties
browser=chrome          # chrome or firefox
url=https://www.flipkart.com/
searchKeyword=mobiles
```

---

## 🧪 Running Tests

### Via Maven
```bash
mvn test
```

### Via IDE (Eclipse / IntelliJ)
Right-click `testng.xml` → **Run As → TestNG Suite**

### Standalone CLI Runner
`FlipkartAutomation.java` can also be run as a plain Java `main()` — it prompts for browser choice at the terminal:

```bash
mvn exec:java -Dexec.mainClass="FlipkartAutomation.FlipkartAutomation"
# Then enter: Chrome or Firefox
```

---

## 📐 Architecture

```
FlipkartTest (TestNG)
    │
    ├── BaseTest           ← Reads config.properties, launches WebDriver
    │
    ├── FlipkartPage       ← Page Object for search + filter + sort actions
    │
    └── ExcelUtils         ← Reads testdata.xlsx, writes OutputResults.xlsx
```

The project follows the **Page Object Model (POM)** pattern — UI locators and interactions are encapsulated in page classes, keeping the test class clean and focused on assertions.

---

## 📊 Excel Files

| File | Location | Purpose |
|---|---|---|
| `testdata.xlsx` | `src/test/resources/` | Input — row 1, col 0 is read as the search keyword |
| `OutputResults.xlsx` | `src/test/resources/` | Output — top 5 mobile names and prices written after each run |

---

## 🛠️ Tech Stack

| Tool | Version | Purpose |
|---|---|---|
| Java | 11+ | Language |
| Selenium WebDriver | 4.27.0 | Browser automation |
| TestNG | 7.7.0 | Test framework |
| Apache POI | 5.2.3 | Excel read/write |
| WebDriverManager | 5.6.3 | Automatic driver management |
| Maven | 3.6+ | Build & dependency management |

---

## ⚠️ Notes

- Flipkart's UI and CSS class names change frequently. Locators in `FlipkartPage.java` and `FlipkartAutomation.java` (e.g., `RG5Slk`, `hZ3P6w`) may need updating if the site is redesigned.
- The **Android Pie** OS filter is silently skipped if not found, so the test won't fail due to Flipkart removing old filter options.
- `Thread.sleep()` calls are used for page stability — consider replacing with explicit waits for more robust execution.
