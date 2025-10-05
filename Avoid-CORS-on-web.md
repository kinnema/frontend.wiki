# How to Avoid CORS Issues Using the "Allow CORS: Access-Control-Allow-Origin" Chrome Extension

Cross-Origin Resource Sharing (CORS) is a browser security feature that restricts web pages from making requests to a different domain than the one that served the web page. This can be problematic during development when you need to access APIs or resources hosted on different origins.

One quick workaround for local development is to use a browser extension that temporarily disables CORS enforcement. The [Allow CORS: Access-Control-Allow-Origin](https://chromewebstore.google.com/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf?pli=1) extension for Google Chrome is designed for this purpose.

> **Warning:**  
> Disabling CORS can expose your browser to security risks. Only use this extension for local development and never in production environments.

---

## Steps to Use the Extension

### 1. Install the Extension

- Visit the [extension's Chrome Web Store page](https://chromewebstore.google.com/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf?pli=1).
- Click the **"Add to Chrome"** button.
- Confirm by clicking **"Add extension"** in the popup dialog.

### 2. Enable the Extension

- After installation, you should see the extension icon (a green circle with "CORS") in your browser toolbar.
- Click the icon.  
    - If it's **grey**, CORS is not being bypassed.
    - If it's **colored**, CORS is being bypassed.
- Toggle the extension ON to allow CORS headers for all sites.

### 3. Configure (Optional)

- By default, the extension adds the following headers to all responses:
    - `Access-Control-Allow-Origin: *`
    - `Access-Control-Allow-Methods: GET, POST, PUT, DELETE, PATCH, OPTIONS`
    - `Access-Control-Allow-Headers: *`
- If you need more fine-grained control, right-click the extension icon and choose **Options** to adjust which headers are set.

### 4. Use Your Application

- With the extension enabled, try making the cross-origin request again from your web application.
- The extension will inject the necessary CORS headers, bypassing browser restrictions.

---

## Important Notes

- **For Development Only:**  
  Never use this extension for normal browsing or in production. It can make your browser vulnerable to malicious sites.

- **Disable When Not Needed:**  
  Always turn off the extension when you are not actively developing with it.

- **Alternative Approaches:**  
  The best practice is to configure the server you are requesting data from to send the correct CORS headers. Use this extension only as a last resort or for quick prototyping.

---

## Troubleshooting

- If you don't see the extension icon, click the puzzle piece (Extensions) in Chrome and pin the extension.
- If your requests still fail, check that the extension is enabled and reload your page.
- Some APIs may implement their own CORS checks and may still reject requests.

---

## Further Reading

- [Cross-Origin Resource Sharing (MDN)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)
- [Why CORS exists (Jake Archibald)](https://jakearchibald.com/2016/cors/)