# CSS Explanation Notes

---

# Universal Selector

## What to Code

```css
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}
```

## Why to Code This

### `margin: 0`
Remove default outside spacing added by browser.

### `padding: 0`
Remove default inside spacing added by browser.

### `box-sizing: border-box`
Keep padding INSIDE width and height.

Makes layout easier to control.

### `font-family`
Set default font for whole website.

---

# Body Styling

## What to Code

```css
body {
  background: #f2f2f2;
}
```

## Why to Code This

### `background`
Add gray background behind phone UI.

Makes phone stand out better.

---

# Main App Container

## What to Code

```css
.app {
  display: flex;
  justify-content: center;
  align-items: center;
  gap: 40px;
  min-height: 100vh;
  padding: 40px;
}
```

## Why to Code This

### `display: flex`
Place phone screens side-by-side.

### `justify-content: center`
Center phones horizontally.

### `align-items: center`
Center phones vertically.

### `gap: 40px`
Create spacing between phones.

### `min-height: 100vh`
Take full screen height.

Needed for vertical centering.

### `padding: 40px`
Add spacing around layout.

---

# Phone Container

## What to Code

```css
.phone {
  width: 300px;
  height: 620px;

  background: linear-gradient(
    to bottom,
    #005bbb,
    #0077ff
  );

  border-radius: 6px;

  overflow: hidden;

  position: relative;
}
```

## Why to Code This

### `width`
Set phone width.

### `height`
Set phone height.

### `background: linear-gradient`
Create blue gradient background.

### `border-radius`
Make phone corners rounded.

### `overflow: hidden`
Hide anything going outside phone.

### `position: relative`
Allow absolute positioning inside phone.

---

# Status Bar

## What to Code

```css
.status-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;

  color: white;

  padding: 15px 18px;

  font-size: 14px;
}
```

## Why to Code This

### `display: flex`
Place time and icons in one row.

### `justify-content: space-between`
Push time left and icons right.

### `align-items: center`
Align items vertically.

### `color: white`
Make text visible on blue background.

### `padding`
Add spacing inside status bar.

### `font-size`
Control text size.

---

# Icons Container

## What to Code

```css
.icons {
  display: flex;
  gap: 8px;
}
```

## Why to Code This

### `display: flex`
Place icons horizontally.

### `gap`
Add spacing between icons.

---

# Splash Screen Logo Container

## What to Code

```css
.logo-center {
  height: 85%;

  display: flex;
  justify-content: center;
  align-items: center;
}
```

## Why to Code This

### `height: 85%`
Take most of phone height.

### `display: flex`
Enable flexbox.

### `justify-content: center`
Center logo horizontally.

### `align-items: center`
Center logo vertically.

---

# Logo Styling

## What to Code

```css
.logo-center h1,
.top-logo h1 {
  color: white;
  letter-spacing: 2px;
  font-size: 42px;
}
```

## Why to Code This

### `color`
Make logo white.

### `letter-spacing`
Add spacing between letters.

### `font-size`
Make logo bigger.

---

# Top Logo Container

## What to Code

```css
.top-logo {
  text-align: center;
  margin-top: 40px;
}
```

## Why to Code This

### `text-align: center`
Center logo text.

### `margin-top`
Move logo downward.

---

# Login Card

## What to Code

```css
.card {
  width: 85%;

  background: white;

  margin: 40px auto;

  border-radius: 12px;

  padding: 25px 20px;
}
```

## Why to Code This

### `width`
Keep card responsive inside phone.

### `background`
Create white card.

### `margin: auto`
Center card horizontally.

### `border-radius`
Make card corners rounded.

### `padding`
Add spacing inside card.

---

# Input Fields

## What to Code

```css
.card input {
  width: 100%;

  border: none;

  border-bottom: 1px solid #999;

  padding: 12px 0;

  font-size: 15px;

  outline: none;
}
```

## Why to Code This

### `width: 100%`
Take full card width.

### `border: none`
Remove default browser border.

### `border-bottom`
Create underline input style.

### `padding`
Add spacing inside input.

### `font-size`
Control text size.

### `outline: none`
Remove default blue outline.

---

# Password Field

## What to Code

```css
.password-field {
  position: relative;
}
```

## Why to Code This

### `position: relative`
Allow icon positioning inside input field.

---

# Face ID Icon

## What to Code

```css
.face-id {
  position: absolute;

  right: 5px;
  top: 12px;

  font-size: 22px;

  color: gray;
}
```

## Why to Code This

### `position: absolute`
Place icon freely inside container.

### `right`
Move icon from right side.

### `top`
Move icon downward.

### `font-size`
Control icon size.

### `color`
Change icon color.

---

# Remember Section

## What to Code

```css
.remember {
  display: flex;
  align-items: center;

  gap: 10px;

  margin: 20px 0;
}
```

## Why to Code This

### `display: flex`
Place check and text in one row.

### `align-items: center`
Align items vertically.

### `gap`
Add spacing between items.

### `margin`
Add top and bottom spacing.

---

# Check Circle

## What to Code

```css
.check {
  background: #2ecc71;

  color: white;

  width: 24px;
  height: 24px;

  border-radius: 50%;

  display: flex;
  justify-content: center;
  align-items: center;

  font-size: 14px;
}
```

## Why to Code This

### `background`
Create green circle.

### `color`
Make checkmark white.

### `width` and `height`
Create square size.

### `border-radius: 50%`
Turn square into circle.

### `display: flex`
Enable centering.

### `justify-content: center`
Center horizontally.

### `align-items: center`
Center vertically.

### `font-size`
Control icon size.

---

# Buttons

## What to Code

```css
.primary-btn,
.secondary-btn {
  width: 100%;

  padding: 12px;

  border: none;

  border-radius: 10px;

  background: #0066d6;

  color: white;

  font-size: 16px;

  cursor: pointer;
}
```

## Why to Code This

### `width`
Make button full width.

### `padding`
Increase button size.

### `border: none`
Remove default border.

### `border-radius`
Round button corners.

### `background`
Set blue button color.

### `color`
Make text white.

### `font-size`
Control text size.

### `cursor: pointer`
Show hand cursor on hover.

---

# Secondary Button Margin

## What to Code

```css
.secondary-btn {
  margin-top: 20px;
}
```

## Why to Code This

### `margin-top`
Create spacing above second button.

---

# Forgot Password Text

## What to Code

```css
.forgot {
  text-align: center;

  color: #0066d6;

  margin-top: 15px;

  font-size: 14px;

  cursor: pointer;
}
```

## Why to Code This

### `text-align`
Center text.

### `color`
Make text blue.

### `margin-top`
Add spacing above text.

### `font-size`
Control text size.

### `cursor`
Show hand cursor.

---

# Footer Links

## What to Code

```css
.footer-links {
  margin-top: 25px;

  display: flex;

  justify-content: space-between;

  font-size: 13px;

  color: #0066d6;
}
```

## Why to Code This

### `margin-top`
Add spacing above footer.

### `display: flex`
Place links horizontally.

### `justify-content: space-between`
Create equal spacing.

### `font-size`
Control text size.

### `color`
Make footer links blue.
