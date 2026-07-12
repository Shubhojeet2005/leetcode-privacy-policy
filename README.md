# Privacy Policy for LeetCode GitHub Tracker Extension

**Last Updated:** July 2026

This privacy policy governs your use of the **LeetCode GitHub Tracker** browser extension. We value your privacy and are committed to protecting it through transparent data handling practices.

## 1. Data Collection and Usage
The extension collects and handles specific types of user data solely to execute its core functionality:
* **Authentication Information:** The extension handles your GitHub OAuth/session tokens to authorize secure code commits to your specified repository. 
* **Website Content & User Activity:** The extension parses `leetcode.com` elements to extract problem details (question title, difficulty, language) and your written code payload only when a submission is successfully made.

## 2. Data Transmission
* **Render Backend:** The parsed problem details and code submissions are transmitted via secure HTTPS connections to our hosted backend on Render. This server acts strictly as a secure mediator to format the data and push commits to GitHub.
* **No Third-Party Sharing:** We do not sell, trade, rent, or transfer your data to any third-party advertising networks, data brokers, or external entities. 

## 3. Data Storage
* **Local Storage:** Your configuration preferences and authentication states are saved locally within your browser using `chrome.storage.local`. 
* **No Database Logging:** Our Render backend functions dynamically to process incoming data streams and pass them to GitHub. We do not permanently log, record, or build profiles out of your personal code solutions on our external servers.

## 4. Policy Compliance
This extension strictly complies with the Developer Policies for the Microsoft Edge Add-ons Store and Chrome Web Store, ensuring:
* Data is used exclusively for its narrow, stated single purpose.
* No data is used to determine creditworthiness or for lending purposes.

## 5. Contact
If you have any questions regarding this policy or the extension's data practices, feel free to open an issue in this repository.
