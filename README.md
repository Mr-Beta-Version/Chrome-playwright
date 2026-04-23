# Chrome-playwright
Real Profile Automate using playwright

# Step 1: Find Your Chrome Profile Name

1. Open Google Chrome with the profile you want.
2. In the address bar type:

```
chrome://version
```

3. Look for **Profile Path**.

Example:

```
C:\Users\User\AppData\Local\Google\Chrome\User Data\Profile 1
```

4. Install playwright
```
pip install playwright
playwright install
```

5. Automate NOw
```
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch_persistent_context(
        user_data_dir="/home/your_username/.config/google-chrome",
        headless=False
    )

    page = browser.new_page()
    page.goto("https://facebook.com")
```
