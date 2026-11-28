# Privacy Policy for "Thank God" Chrome Extension

**Last Updated: November 28, 2026**

Your privacy is our sacred priority. This Privacy Policy explains how the "Thank God" Chrome extension handles your data with absolute transparency.

### 1. Data Collection and Usage
The "Thank God" extension is built with a **privacy-first, local-only** philosophy.

- **No Personal Data Collection**: We do not collect, store, or transmit any personal information - including names, email addresses, or account details - to any external servers.
- **Local Storage**: All data you generate is stored exclusively on your device using the `chrome.storage.local` and `chrome.storage.sync` APIs. This includes:
    - **Gratitude Journal**: Your personal reflections and journal entries remain 100% private on your device.
    - **Saved Favorites**: Blessings and quotes you choose to save for future reflection.
    - **Recent History**: The list of recent blessings you have encountered.
    - **Progress & Achievements**: Your daily streaks and unlocked spiritual milestones.
- **Data Syncing**: Your extension preferences (e.g., visual theme, notification schedules, speech settings, and content categories) are stored using the `chrome.storage.sync` API. If Chrome sync is enabled, these settings are synchronized across your own devices logged into Chrome via your Google Account. We (the developers) do not collect or have access to this data.
- **No Tracking**: We do not use cookies, analytics, tracking scripts, or advertisements. Your journey is private and uninterrupted.

### 2. Permissions and Page Interaction
The extension requests specific permissions to provide a seamless spiritual experience:

- **`storage`**: Essential for saving your journal, favorites, settings, and stats locally.
- **`tabs`**: Used solely to check whether the active or open tab matches an excluded or user-disabled website (for the "Disable for this website" control and Floating Sanctuary delivery) and to open or focus the extension's Dashboard tab. We never read, log, or transmit your browsing history or page titles.
- **`scripting`**: Required to safely inject the gentle Floating Sanctuary bubble interface into eligible pages you browse at your scheduled times.
- **`alarms`**: Used to schedule daily reminder notifications at your chosen times.
- **`notifications`**: Required to deliver daily blessings, motivations, or affirmations directly to your desktop/system notification area.
- **Content Scripts & Host Permissions (`<all_urls>`)**: Used exclusively to display the **Floating Sanctuary** bubble on web pages you browse at your scheduled times.
    - **Intelligent Exclusion**: To respect your focused workspace, the extension automatically excludes Google domains (such as Google Search, Docs, Sheets, and Drive), internal browser pages, and any domains you add to your personal **Disabled Websites** list from bubble injection.
    - **Privacy Guarantee**: While the extension has permission to display the sanctuary on web pages, it **does not read, record, or transmit** any content from the websites you visit, nor does it track your browsing history.

### 3. External Links and Services
- **Local Execution**: All blessing libraries, audio text-to-speech, and core features execute entirely locally within the extension package.
- **External Connections**: Clicking external links within the extension (such as the Support link, the community Prayer Room, or the Thank God Music Store) opens those official web pages in a new browser tab. These sites are subject to their own standard website privacy policies.
- **No Data Sharing**: The extension itself does not transmit, share, or expose any of your local extension data (such as journal entries, streaks, or favorites) when opening these external links.

### 4. Security
Your data remains entirely under your control. Since no data is transmitted to our servers, your information is as secure as your own Google account and local machine.

### 5. Changes to This Policy
We may update this Privacy Policy to reflect changes in functionality or best practices. Any updates will be noted by the "Last Updated" date at the top of this document.

### 6. Contact
If you have any questions about this Privacy Policy, please reach out through the Chrome Web Store developer support channel.

---
*By using the "Thank God" extension, you agree to the terms outlined in this Privacy Policy.*
