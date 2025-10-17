# Online QR Generator E2E — Selenium + Java

Automated end‑to‑end (E2E) UI flow for https://online-qr-generator.com using Selenium WebDriver (Java). This project is a minimal, demo/regression script that signs up a user and creates multiple QR content types (Website, List of Links, vCard, Business, YouTube, Facebook, Instagram, Social Media, WhatsApp, PDF, Menu, Coupon, Wi‑Fi), including modal walkthroughs and file upload.

Status: MVP demo script — designed for easy cloning and fast local runs.

---

## Features
- ✅ New user registration flow
- ✅ Creates 12+ QR content types end‑to‑end
- ✅ Handles modals, scrolling, and dynamic interactions
- ✅ PDF upload via hidden input (Dropzone)
- ✅ Works with latest Chrome via Selenium Manager (no manual driver download)
- Designed for Java 17+ and Selenium 4.x

---

## Repo layout (recommended)
.
├── src/main/java/StanderdSelenium/
│   └── signup.java          # Main E2E script (MVP)
├── assets/
│   └── sample1.pdf          # Test PDF used in upload step
├── pom.xml                  # Maven config (example below)
└── README.md

Note: Fix any typos in your repo (e.g., `assest` vs `assets`, `StanderdSelenium` if you prefer `StandardSelenium`).

---

## Prerequisites
- Java 17+ installed (java -version)
- Google Chrome installed
- (Recommended) Maven 3.8+
- Internet access to reach the target site
- Place test asset at `assets/sample1.pdf` (or update the path in code)

---

## Quick Start

1. Clone
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>

2. Add test asset
   Place a PDF at `assets/sample1.pdf` (or update the file path used by the test).

3. Run
- Option A — IntelliJ IDEA:
  - Open the project, right-click `signup.java` → Run 'signup.main()'

- Option B — Maven:
  mvn -q -Dexec.mainClass=StanderdSelenium.signup exec:java

---

## Example pom.xml (minimal)
Put this in `pom.xml` (adjust versions as needed):
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0
                             http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>com.example</groupId>
  <artifactId>qr-e2e</artifactId>
  <version>1.0.0</version>

  <properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
    <selenium.version>4.25.0</selenium.version>
  </properties>

  <dependencies>
    <dependency>
      <groupId>org.seleniumhq.selenium</groupId>
      <artifactId>selenium-java</artifactId>
      <version>${selenium.version}</version>
    </dependency>
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.0.0</version>
        <configuration>
          <mainClass>StanderdSelenium.signup</mainClass>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

---

## Recommended stability improvements (code review notes)
These are small, practical changes to make the script more reliable:

- Folder name and asset path
  - Confirm `assets/` exists (you referenced `assest` in your notes — check for that typo).
  - Use a path builder to get an absolute path, e.g.:
    ```java
    String pdfPath = Paths.get("assets", "sample1.pdf").toAbsolutePath().toString();
    uploadInput.sendKeys(pdfPath);
    ```

- Replace Thread.sleep with explicit waits
  - Use WebDriverWait / ExpectedConditions instead of Thread.sleep to avoid flakiness:
    ```java
    WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
    WebElement next = wait.until(ExpectedConditions.elementToBeClickable(By.id("temp_next")));
    next.click();
    ```

- Avoid brittle full XPaths
  - Prefer CSS selectors or shorter XPaths anchored by id/class or data-* attributes.

- Unique test emails
  - Generate a unique email per run to avoid "email already used" errors:
    ```java
    String email = "test+" + System.currentTimeMillis() + "@example.com";
    ```

- Ensure driver cleanup
  - Always call driver.quit() in a finally block so browser processes don't remain:
    ```java
    try {
      // test steps
    } finally {
      if (driver != null) driver.quit();
    }
    ```

- Headless option for CI
  - Add ChromeOptions and `--headless=new` for CI/headless runs.

- PDF upload (Dropzone)
  - The Dropzone UIs are often built on a hidden `<input type="file">`. Prefer locating that input and sending the absolute path rather than trying to drag-and-drop.

---

## Helpful sample snippets

- Chrome headless:
```java
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless=new");
options.addArguments("--window-size=1920,1080");
WebDriver driver = new ChromeDriver(options);
```

- Explicit wait helper:
```java
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement el = wait.until(ExpectedConditions.visibilityOfElementLocated(By.cssSelector(".my-selector")));
el.click();
```

- Upload file via input[type=file]:
```java
WebElement fileInput = driver.findElement(By.cssSelector("input[type='file']"));
String path = Paths.get("assets", "sample1.pdf").toAbsolutePath().toString();
fileInput.sendKeys(path);
```

- Example unique email:
```java
String email = "qa+" + System.currentTimeMillis() + "@example.com";
```

---

## Troubleshooting
- NoSuchElementException / timing issues:
  - Convert sleeps to explicit waits. Use ExpectedConditions for clickable, visible, presenceOfElementLocated.

- File upload fails:
  - Verify you located the correct `<input type="file">`. Provide an absolute path and confirm the file exists.

- Signup email already used:
  - Use unique test email per run (timestamp or GUID).

- Selenium Manager / ChromeDriver:
  - Selenium 4.x uses Selenium Manager to resolve driver binaries automatically. If you experience driver issues, update Selenium dependency to the latest 4.x.

---

## CI (GitHub Actions) — sample workflow
Create `.github/workflows/ci.yml`:
```yaml
name: CI
on: [push, pull_request]
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - name: Install Chrome
        uses: browser-actions/setup-chrome@v1
      - name: Build & Run
        run: |
          mvn -q -Dexec.mainClass=StanderdSelenium.signup exec:java
```
Tip: run Chrome in headless mode on CI.

---

## Best practices for production tests
- Extract page objects (Page Object Model) for maintainability.
- Parameterize test data (emails, base URLs, asset paths).
- Use a test-runner (JUnit/TestNG) to manage setup/teardown and assertions.
- Use separate test accounts or a test environment if possible.
- Capture screenshots on failure for faster debugging.

---

## Contributing
PRs welcome! For significant changes, please open an issue first to discuss scope.

---

## License
MIT — see LICENSE for details.
