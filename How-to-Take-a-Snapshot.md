# How to Take a Snapshot of the Application

## Purpose
This guide documents the exact steps to clone the main branch, run the application, and capture a snapshot using headless browser automation.

> **Note:** This process runs in a containerized environment without a display or headful browser. All screenshots must be captured using headless browser automation.

## Prerequisites
- Node.js installed (v18+ recommended)
- Git installed
- AWS CLI configured for S3 uploads

## Steps to Take a Snapshot

### 1. Clone and Setup Repository
```bash
git clone https://github.com/vinay4appsentinels/simple-dashboard.git
cd simple-dashboard
git checkout main
git pull origin main
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Install Playwright with Chromium
```bash
npm install -D playwright
npx playwright install chromium
npx playwright install-deps chromium  # Install system dependencies
```

### 4. Start the Angular Application
```bash
npx ng serve &
# Wait for: "Angular Live Development Server is listening on localhost:4200"
```

### 5. Create Screenshot Script
Create a file named `screenshot.js`:

```javascript
const { chromium } = require('playwright');

(async () => {
  console.log('Launching headless Chromium browser...');
  const browser = await chromium.launch({ headless: true });
  const page = await browser.newPage();

  console.log('Navigating to http://localhost:4200...');
  await page.goto('http://localhost:4200');

  console.log('Waiting for network to be idle...');
  await page.waitForLoadState('networkidle');

  // Give a bit more time for any animations to complete
  await page.waitForTimeout(1000);

  console.log('Capturing screenshot...');
  await page.screenshot({ path: 'screenshot.png', fullPage: true });

  await browser.close();
  console.log('Screenshot saved: screenshot.png');
})();
```

### 6. Capture Screenshot
```bash
node screenshot.js
```

### 7. Upload to S3
```bash
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
aws s3 cp screenshot.png s3://agent-screenshots-488922454646/vinay4appsentinels/simple-dashboard/issue-12/screenshot-${TIMESTAMP}.png --region us-east-1
```

### 8. Get Pre-signed URL (valid 7 days)
```bash
aws s3 presign s3://agent-screenshots-488922454646/vinay4appsentinels/simple-dashboard/issue-12/screenshot-${TIMESTAMP}.png --region us-east-1 --expires-in 604800
```

### 9. Cleanup
```bash
pkill -f "ng serve"  # Stop the background server
```

## Checklist
- [ ] Repository cloned
- [ ] Main branch checked out and up to date
- [ ] Dependencies installed
- [ ] Playwright installed with Chromium
- [ ] Application running on localhost:4200
- [ ] Headless screenshot captured
- [ ] Screenshot uploaded to S3
- [ ] S3 link attached to the relevant issue

## Important Notes
- **Always use `npx playwright install-deps chromium`** to install required system libraries (libglib, libnss, etc.)
- **Always use headless mode** (`headless: true`) - no display available in containers
- **Use `waitForLoadState('networkidle')`** to ensure the page is fully loaded
- Include timestamps in filenames for traceability
- Pre-signed URLs are valid for 7 days (604800 seconds)

## Example Screenshot
The snapshot method has been tested and verified. Here is an example screenshot:

![Simple Dashboard Screenshot](https://agent-screenshots-488922454646.s3.us-east-1.amazonaws.com/vinay4appsentinels/simple-dashboard/issue-12/screenshot-20260101-174032.png)

## Troubleshooting

### Missing System Libraries
If you encounter errors about missing libraries (e.g., `libnss3`, `libgbm`), run:
```bash
npx playwright install-deps chromium
```

### Application Not Loading
Ensure the Angular development server is fully started before running the screenshot script. Look for:
```
** Angular Live Development Server is listening on localhost:4200 **
```

### Screenshot Is Blank
Add a longer wait time before capturing:
```javascript
await page.waitForTimeout(2000);
```

## Automated Script
For convenience, you can create an all-in-one script:

```bash
#!/bin/bash
# snapshot.sh - Automated snapshot capture

set -e

echo "Starting Angular development server..."
npx ng serve &
SERVER_PID=$!

# Wait for server to be ready
echo "Waiting for server to start..."
sleep 30

echo "Capturing screenshot..."
node screenshot.js

echo "Stopping server..."
kill $SERVER_PID 2>/dev/null || true

echo "Uploading to S3..."
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
aws s3 cp screenshot.png s3://agent-screenshots-488922454646/vinay4appsentinels/simple-dashboard/issue-12/screenshot-${TIMESTAMP}.png --region us-east-1

echo "Done! Screenshot uploaded."
```
