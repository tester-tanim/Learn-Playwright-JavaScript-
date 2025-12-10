# Playwright Cheatsheet 🎭

A quick reference guide to commonly used **Playwright** commands for browser automation and testing (JavaScript/TypeScript).

---

### Browser Start and Close

```js
const { chromium } = require('playwright');

// Start a Chromium browser instance
const browser = await chromium.launch();

// Start a Chrome browser instance
const browser = await chromium.launch({ channel: 'chrome' });

// Start a Microsoft Edge browser instance
const browser = await chromium.launch({ channel: 'msedge' });

// Start a Firefox browser instance
const { firefox } = require('playwright');
const browser = await firefox.launch();

// Start a WebKit browser instance
const { webkit } = require('playwright');
const browser = await webkit.launch();

// Close the browser instance
await browser.close();
```
### Context Management
```js
// Create a new browser context
const context = await browser.newContext();

// Close the browser context
await context.close();
```
### Page / Tab Management
```js
//Open a new page / tab
const page = await context.newPage();

// Wait for a new page / tab to be opened (e.g. from clicking a link with target="_blank")
const newPagePromise = context.waitForEvent('page');
await page.locator('a[target="_blank"]').click();
const newPage = await newPagePromise;

// All pages in context
const pages = context.pages();

// Bring page to front
await page.bringToFront();

// Close page
await page.close();

// Check if closed
page.isClosed();
```
### Page Information
```js
//Get the current page URL
const url = page.url();

//Get the current page title
const title = await page.title();
```
### Page Assertions
```js
Requires import { expect } from '@playwright/test';

//Assert the url of a page equals a specific value
await expect(page).toHaveURL('https://example.com/dashboard');

//Assert the url of a page using a function
await expect(page).toHaveURL(url => {
  return url.pathname === '/results' && url.searchParams.get('page') === '1';
});

//Assert the title of a page equals a specific value
await expect(page).toHaveTitle('Dashboard');
```

### Navigation
```js
//Navigate to a URL
await page.goto('https://example.com');
//Reload the current page 
await page.reload();
//Navigate back in history
await page.goBack();
//Navigate forward in history 
await page.goForward();
```

### Element Selection
```js
//Select an element using a CSS selector
page.locator('#element');
//Select an element containing specific text
page.getByText('Submit');
//Select a form element by its associated label text
page.getByLabel('Username');
//Select an element by its ARIA role and name
page.getByRole('button', { name: 'Submit' });
//Select an input element by its placeholder text
page.getByPlaceholder('Enter your email');
//Select an image element by its alt text
page.getByAltText('Company Logo');
//Select an element by its title attribute
page.getByTitle('Close');
//Select an element by its data-testid attribute
page.getByTestId('submit-button');
```

### Waiting for Element States
```js
await page.locator('#menu').waitFor({ state: 'attached' });
await page.locator('#menu').waitFor({ state: 'visible' });
await page.locator('#menu').waitFor({ state: 'visible', timeout: 1800000 }); // 30 min
await page.locator('#menu').waitFor({ state: 'hidden' });
await page.locator('#menu').waitFor({ state: 'detached' });
```
### Element State
```js
await page.locator('#el').textContent();
await page.locator('#el').innerText();
await page.locator('#el').innerHTML();
await page.locator('#el').outerHTML();
await page.locator('#el').getAttribute('href');
await page.locator('#input').inputValue();
await page.locator('#el').boundingBox();

await page.locator('#el').isVisible();
await page.locator('#el').isHidden();
await page.locator('#el').isEnabled();
await page.locator('#el').isDisabled();
await page.locator('#checkbox').isChecked();
await page.locator('#input').isEditable();
```
### Element Assertions
```js
await expect(page.locator('#el')).toBeAttached();
await expect(page.locator('#el')).toBeVisible();
await expect(page.locator('#el')).toBeHidden();
await expect(page.locator('#el')).toContainText('Welcome Master Bruce');
await expect(page.locator('#el')).toContainText('wElComE mAster bRuCe', { ignoreCase: true });
await expect(page.locator('#el')).not.toContainText('Error');
await expect(page.locator('#input')).toHaveValue('Hello World');
await expect(page.locator('#multi')).toHaveValues(['red', 'green']);
await expect(page.locator('#el')).toHaveClass('error');
await expect(page.locator('#el')).not.toHaveClass('error');
await expect(page.locator('#el')).toHaveCSS('display', 'block');
await expect(page.locator('#el')).toHaveAttribute('alt-text', 'Company Logo');
await expect(page.locator('#checkbox')).toBeChecked();
await expect(page.locator('#checkbox')).not.toBeChecked();
await expect(page.locator('#el')).toBeEnabled();
await expect(page.locator('#el')).toBeDisabled();
await expect(page.locator('#el')).toBeFocused();
```

### Click / Hover / Drag and Drop
```js
await page.locator('#btn').click();
await page.locator('#btn').click({ button: 'right' });
await page.locator('#btn').dblclick();
await page.locator('#btn').click({ modifiers: ['Control'] });
await page.locator('#btn').click({ position: { x: 10, y: 5 } });
await page.locator('#btn').hover();
await page.locator('#btn').hover({ position: { x: 10, y: 5 } });

await page.locator('#source').dragTo(page.locator('#target'));
await page.locator('#source').dragTo(page.locator('#target'), {
  sourcePosition: { x: 10, y: 5 },
  targetPosition: { x: 10, y: 5 }
});
```

### Mouse
```js
await page.mouse.move(100, 200);
await page.mouse.click(100, 200);
await page.mouse.click(100, 200, { button: 'right' });
await page.mouse.dblclick(100, 200);
await page.mouse.down();
await page.mouse.up();
await page.mouse.down({ button: 'right' });
await page.mouse.up({ button: 'right' });
await page.mouse.wheel(0, 100);
```

### Form Interactions
```js
await page.locator('#input').fill('Hello World');
await page.locator('#input').press('Enter');
await page.locator('#input').press('Control+A');
await page.locator('#input').pressSequentially('Hello', { delay: 100 });
await page.locator('#input').clear();

await page.locator('#checkbox').check();
await page.locator('#checkbox').uncheck();

await page.locator('select').selectOption('Red');
await page.locator('select').selectOption(['Red', 'Green']);
```

### Keyboard
```js
await page.keyboard.press('Enter');
await page.keyboard.press('Control+A');
await page.keyboard.type('Hello World');
await page.keyboard.type('Hello World', { delay: 100 });
await page.keyboard.down('Shift');
await page.keyboard.up('Shift');
```

### Focus & Scroll
```js
await page.locator('#input').focus();
await page.locator('#input').blur();
await page.locator('#el').scrollIntoViewIfNeeded();
await page.locator('#el').selectText();
```
### File Upload & Download
```js
// Upload
await page.locator('input[type=file]').setInputFiles('path/to/file.png');
await page.locator('input[type=file]').setInputFiles(['file1.png', 'file2.png']);

// From memory
await page.locator('input[type=file]').setInputFiles([{
  name: 'data.txt',
  mimeType: 'text/plain',
  buffer: Buffer.from('Hello World')
}]);

// Clear
await page.locator('input[type=file]').setInputFiles([]);

// Download
const [download] = await Promise.all([
  page.waitForEvent('download'),
  page.locator('#link').click()
]);
await download.saveAs('report.pdf');
```

### Evaluate JavaScript
```js
await page.evaluate('1 + 2');
await page.evaluate(() => alert('hi'));
await page.evaluate(([a, b]) => a + b, [5, 10]);

Dialogs (alert, confirm, prompt)
JavaScriptpage.on('dialog', async dialog => {
  console.log(dialog.message());
  await dialog.accept();        // or dismiss()
  // await dialog.accept('Text for prompt');
});
```

### Cookies
```js
// Get all cookies for the current context
await context.cookies();
// Add cookies to the current context
await context.addCookies([
   name: 'session-id', 
   value: 'abc123', 
   domain: 'example.com', 
   path: '/', 
   expires: 24 * 60 * 60, // 1 day from now
   httpOnly: true, 
   secure: true, 
   sameSite: 'Lax']);
// Clear all cookies in the current context
await context.clearCookies();
// Clear a cookie with a specific name
await context.clearCookies({ name: 'session' });
// Clear cookies for a specific domain
await context.clearCookies({ domain: 'example.com' });
```
### Viewport & Screenshots
```js
// Viewport / Window Size
page.viewportSize();
// Set the viewport size
await page.setViewportSize({ width: 1280, height: 720 });

// Take a screenshot of a specific element
await page.screenshot({ path: 'screenshot.png' });
// Take a screenshot of the entire page
await page.screenshot({ path: 'full.png', fullPage: true });
await page.locator('#el').screenshot({ path: 'el.png' });
```
### Happy automating with Playwright!
