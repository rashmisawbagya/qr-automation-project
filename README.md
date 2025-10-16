Online QR Generator E2E — Selenium + Java

Automated end‑to‑end (E2E) UI flow for online-qr-generator.com using Selenium WebDriver (Java). The script performs a full signup and creates multiple QR code types (Website, List of Links, vCard, Business, YouTube, Facebook, Instagram, Social Media, WhatsApp, PDF, Menu, Coupon, Wi‑Fi), including modal walkthroughs and file upload.
Status: MVP script for demo/regression. Designed for easy cloning and quick runs.
:sparkles:
Features
:white_check_mark: New user registration flow
:white_check_mark: Creates 12+ QR content types end‑to‑end
:white_check_mark: Handles modals, scrolls, and dynamic interactions
:white_check_mark: PDF upload via hidden input (Dropzone)
:white_check_mark: Works on latest Chrome with Selenium Manager (no manual driver download)
:bricks: Tech Stack
Language: Java 17+
Automation: Selenium WebDriver 4.x
Browser: Google Chrome (latest)
Build/Run: Maven (recommended) or IDE (IntelliJ IDEA)
:file_folder: Project Structure (suggested)
./
├── src/main/java/StanderdSelenium/
│   └── signup.java          # Main E2E script
├── assets/
│   └── sample1.pdf          # Test PDF used in upload step
├── pom.xml                  # Maven config (optional, example below)
└── README.md
Note: The code references assest/sample1.pdf. Place your test file at assets/sample1.pdf or update the path in code.
:gear: Prerequisites
Java 17 or newer (java -version)
Google Chrome installed
(Recommended) Maven 3.8+
Internet access to reach the target site
:rocket: Quick Start
1) Clone
   git clone https://github.com/<your-username>/<your-repo>.git
   cd <your-repo>
2) Add test asset
   Place a PDF at assets/sample1.pdf (or update the file path in code).
3) Run
   Option A – IntelliJ IDEA:
   Open the project
   Right‑click signup.java ➜ Run 'signup.main()'
   Option B – Maven (example pom.xml below):
   mvn -q -Dexec.mainClass=StanderdSelenium.signup exec:java
   :jigsaw: Example pom.xml
   Minimal dependencies for Selenium + Exec plugin. Adjust versions as needed.
   <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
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
    <!-- (Optional) WebDriverManager if you prefer explicit driver mgmt
    <dependency>
      <groupId>io.github.bonigarcia</groupId>
      <artifactId>webdrivermanager</artifactId>
      <version>5.9.2</version>
    </dependency> -->
  </dependencies>

  <build>
    <plugins>
      <plugin>
        <groupId>org.codehaus.mojo</groupId>
        <artifactId>exec-maven-plugin</artifactId>
        <version>3.5.0</version>
        <configuration>
          <mainClass>StanderdSelenium.signup</mainClass>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
:closed_lock_with_key: Environment & Test Data
   Key Where Notes     Signup Email In code Replace with a unique inbox or temp mail if the site enforces uniqueness   Password In code For demo only; store secrets securely for real projects   PDF path assets/sample1.pdf Ensure the file exists
:brain: Stability & Best Practices
This repo intentionally keeps the script simple for demo speed. For production‑grade tests:
Prefer explicit waits over sleeps:
WebDriverWait wait = new WebDriverWait(driver, Duration.ofSeconds(10));
WebElement next = wait.until(ExpectedConditions.elementToBeClickable(By.id("temp_next")));
next.click();
Use robust locators: avoid brittle full XPaths like //*[@id="step1"]/div/div/div[11]/button/div/input.
Extract page objects: create small, reusable methods per page/action (Page Object Model).
Parameterize test data: move emails, URLs, and titles to a config file.
Headless CI runs: enable Chrome headless for pipelines.
:test_tube: Headless Run (optional)
Add before creating ChromeDriver:
import org.openqa.selenium.chrome.ChromeOptions;
ChromeOptions options = new ChromeOptions();
options.addArguments("--headless=new");
WebDriver driver = new ChromeDriver(options);
:hammer_and_wrench: Common Issues
NoSuchElementException / timing issues: replace Thread.sleep with WebDriverWait.
File upload fails: ensure the <input type="file"> selector is correct and the file path is absolute.
Sign‑up email already used: update the email to a fresh one per run.
assest vs assets typo: make sure your folder path matches the code or fix the reference.
:robot_face: GitHub Actions (CI) — sample workflow
Create .github/workflows/ci.yml:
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
:handshake: Contributing
PRs welcome! Please open an issue first to discuss significant changes.
:scroll: License
MIT — see LICENSE for details