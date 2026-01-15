# Size Calculator Widget - Complete Documentation

## Table of Contents
1. [How the Sizing Algorithm Works](#how-the-sizing-algorithm-works)
2. [How to Edit Sizing Rules](#how-to-edit-sizing-rules)
3. [Embedding in Salla Product Pages](#embedding-in-salla-product-pages)
4. [Customization Guide](#customization-guide)
5. [Troubleshooting](#troubleshooting)

---

## How the Sizing Algorithm Works

### Overview
The calculator uses a **6-step decision process** to determine the best size for each customer based on their measurements and body type.

### Step-by-Step Algorithm Explanation

#### **STEP 1: Calculate BMI (Body Mass Index)**
- Formula: `BMI = Weight(kg) / (Height(m) × Height(m))`
- Purpose: Helps understand the customer's body composition
- Example: 75kg person at 175cm = BMI of 24.5 (normal range)

#### **STEP 2: Apply Body Type Adjustment**
- **Chest-dominant (رياضي)**: +2cm to chest measurement
  - Reason: Muscular builds need extra room in the chest
- **Belly-dominant (بطن بارز)**: +3cm to chest measurement
  - Reason: Compression shirts need more stretch for midsection
- **Balanced (متوازن)**: No adjustment
  - Reason: Standard proportions fit well

#### **STEP 3: Apply Height Adjustment**
- **Very Tall (>185cm)**: +2cm adjustment
  - Reason: Taller people need longer garments, size up for length
- **Very Short (<165cm)**: -2cm adjustment
  - Reason: Shorter people may swim in larger sizes, size down
- **Average Height (165-185cm)**: No adjustment

#### **STEP 4: Apply Weight/BMI Adjustment**
- **High BMI (>30)**: +2cm adjustment
  - Reason: More body mass requires roomier fit for comfort
- **Low BMI (<18.5)**: -1cm adjustment
  - Reason: Leaner builds don't need as much fabric
- **Normal BMI (18.5-30)**: No adjustment

#### **STEP 5: Match to Size Range**
The algorithm compares the adjusted chest measurement against these ranges:
- **S**: 84-91 cm
- **M**: 92-99 cm
- **L**: 100-107 cm
- **XL**: 108-115 cm
- **XXL**: 116-123 cm
- **XXXL**: 124-135 cm

If the adjusted measurement falls within a range, that size is selected.

If the measurement is between ranges (e.g., 91.5cm), the algorithm finds the **closest midpoint**.

#### **STEP 6: Return Recommendation**
The selected size and a friendly description are displayed to the customer.

### Real-World Examples

**Example 1: Average Build**
- Chest: 95cm, Height: 175cm, Weight: 75kg, Body Type: Balanced
- Adjustments: None (all values in normal range)
- Adjusted Chest: 95cm
- **Result: Size M** (falls in 92-99cm range)

**Example 2: Athletic Build**
- Chest: 105cm, Height: 182cm, Weight: 90kg, Body Type: Chest-dominant
- Adjustments: +2cm (body type)
- Adjusted Chest: 107cm
- **Result: Size L** (107cm is at the top of 100-107cm range)

**Example 3: Tall with Belly**
- Chest: 100cm, Height: 188cm, Weight: 95kg, Body Type: Belly-dominant
- Adjustments: +3cm (body type) + 2cm (tall) = +5cm
- Adjusted Chest: 105cm
- **Result: Size L** (105cm falls in 100-107cm range)

**Example 4: Short and Light**
- Chest: 92cm, Height: 162cm, Weight: 65kg, Body Type: Balanced
- Adjustments: -2cm (short)
- Adjusted Chest: 90cm
- **Result: Size S** (90cm falls in 84-91cm range)

---

## How to Edit Sizing Rules

### Location of Editable Code
All sizing rules are in the **`SIZING_CONFIG`** object at the top of the JavaScript section.

Open `size-calculator-widget.html` and find this section (around line 250):

```javascript
const SIZING_CONFIG = {
    chestRanges: { ... },
    heightAdjustment: { ... },
    bmiThresholds: { ... },
    bodyTypeAdjustment: { ... },
    sizeDescriptions: { ... }
};
```

### What You Can Edit

#### 1. **Chest Size Ranges** (Most Common Edit)

**What it does:** Defines the chest measurement ranges for each size.

**How to edit:**
```javascript
chestRanges: {
    'S': [84, 91],    // Change these numbers [min, max]
    'M': [92, 99],
    'L': [100, 107],
    'XL': [108, 115],
    'XXL': [116, 123],
    'XXXL': [124, 135]
}
```

**Example:** To make size M fit larger chests (95-103cm):
```javascript
'M': [95, 103],  // Changed from [92, 99]
```

**Important:** Make sure ranges don't overlap! Each range should start where the previous one ends.

#### 2. **Height Adjustment Thresholds**

**What it does:** Determines when height affects size recommendation.

**How to edit:**
```javascript
heightAdjustment: {
    veryShort: 165,  // Below this height = size down tendency
    veryTall: 185    // Above this height = size up tendency
}
```

**Example:** If your customers are generally taller:
```javascript
heightAdjustment: {
    veryShort: 170,  // Raised from 165
    veryTall: 190    // Raised from 185
}
```

#### 3. **Body Type Adjustments**

**What it does:** How much to adjust the chest measurement for each body type (in centimeters).

**How to edit:**
```javascript
bodyTypeAdjustment: {
    chest: 2,     // Chest-dominant adjustment in cm
    belly: 3,     // Belly-dominant adjustment in cm
    balanced: 0   // Balanced (no adjustment)
}
```

**Example:** To make belly-dominant size up more aggressively:
```javascript
bodyTypeAdjustment: {
    chest: 2,
    belly: 5,    // Changed from 3 to 5
    balanced: 0
}
```

#### 4. **Size Descriptions**

**What it does:** The friendly text shown to customers for each size.

**How to edit:**
```javascript
sizeDescriptions: {
    'S': 'مناسب للبنية النحيفة إلى المتوسطة',
    'M': 'مناسب للبنية المتوسطة',
    // ... etc
}
```

Just change the text inside the quotes. Keep it short and helpful.

#### 5. **BMI Thresholds** (Advanced)

**What it does:** Defines BMI ranges that affect sizing.

**How to edit:**
```javascript
bmiThresholds: {
    underweight: 18.5,
    normal: 25,
    overweight: 30
}
```

**Note:** These are medical BMI standards. Only change if you have specific data about your customers.

### Testing Your Changes

After editing any values:

1. **Save the file**
2. **Open it in a web browser**
3. **Test with known customer measurements:**
   - Use measurements from customers who were happy with their size
   - Use measurements from customers who returned items (to verify the new logic would've helped)
4. **Check edge cases:**
   - Test the boundaries between sizes (e.g., 91cm, 92cm)
   - Test very tall/short customers
   - Test all three body types

---

## Embedding in Salla Product Pages

### Method 1: Direct HTML Injection (Recommended)

This method embeds the calculator directly on your product pages.

#### **Step 1: Access Your Salla Theme Editor**
1. Log in to your Salla store dashboard
2. Go to **المتجر** (Store) → **التصميم** (Design) → **تحرير الثيم** (Edit Theme)

#### **Step 2: Locate Product Page Template**
1. In the theme editor, find the product page template
2. Look for files named:
   - `product.twig`
   - `product-single.twig`
   - `pages/product.twig`

#### **Step 3: Insert the Widget Code**
1. Open the file `size-calculator-widget.html`
2. **Copy everything from `<div class="size-calculator-widget">` to its closing `</div>`**
3. In your Salla product template, find where you want the calculator to appear:
   - Before the "Add to Cart" button, OR
   - In the product description section, OR
   - In a custom tab

4. Paste the copied code there

#### **Step 4: Add the CSS**
1. In your theme's CSS file (usually `style.css` or in a `<style>` tag in the template):
2. Copy all the CSS from the `<style>` section of `size-calculator-widget.html`
3. Paste it into your theme's CSS file

#### **Step 5: Add the JavaScript**
1. Copy all the JavaScript from the `<script>` section
2. Paste it either:
   - At the bottom of your product template (before `</body>`)
   - In your theme's `main.js` file

#### **Step 6: Save and Publish**
1. Save all changes
2. Preview the product page
3. Test the calculator
4. Publish your theme

### Method 2: Using Salla's Custom HTML Block

If your theme supports custom HTML blocks:

1. Go to **المنتجات** (Products) → Edit a product
2. Look for "Custom HTML" or "وصف HTML مخصص" section
3. Paste the **entire contents** of `size-calculator-widget.html`
4. Save the product

**Note:** This method embeds the calculator on a single product. For multiple products, use Method 1.

### Method 3: External Hosting (iframe)

If you prefer to host the calculator separately:

1. Upload `size-calculator-widget.html` to your web hosting
2. In your Salla product page, add:
   ```html
   <iframe
       src="https://your-domain.com/size-calculator-widget.html"
       width="100%"
       height="700px"
       frameborder="0"
       style="border: none; max-width: 600px; margin: 0 auto; display: block;">
   </iframe>
   ```

---

## Customization Guide

### Changing Colors

#### Primary Button Color
Find this CSS (around line 130):
```css
.calculate-button {
    background: #2563eb;  /* Change this color */
}

.calculate-button:hover {
    background: #1d4ed8;  /* Change hover color */
}
```

#### Result Box Color
Find this CSS (around line 155):
```css
.result-container {
    background: #f0f9ff;    /* Background color */
    border: 2px solid #2563eb;  /* Border color */
}

.result-size {
    color: #2563eb;  /* Size text color */
}
```

### Changing Text/Language

The widget is in Arabic by default. To convert to English:

1. Change `<html lang="ar" dir="rtl">` to `<html lang="en" dir="ltr">`
2. Replace all Arabic text with English:
   - Form labels
   - Button text
   - Size descriptions
   - Error messages

**Example:**
```javascript
// Change from Arabic to English
sizeDescriptions: {
    'S': 'Suitable for slim to average build',
    'M': 'Suitable for average build',
    'L': 'Suitable for average to full build',
    // ... etc
}
```

### Adding More Sizes

To add size XS or 4XL:

1. **Add to chest ranges:**
```javascript
chestRanges: {
    'XS': [78, 83],  // New size
    'S': [84, 91],
    // ... rest of sizes
    'XXXL': [124, 135],
    '4XL': [136, 145]  // New size
}
```

2. **Add descriptions:**
```javascript
sizeDescriptions: {
    'XS': 'مناسب للبنية النحيفة جداً',
    // ... other sizes
    '4XL': 'مناسب للبنية الضخمة للغاية'
}
```

### Removing Input Fields

If you don't need weight or body type:

1. **Remove from HTML** (delete the entire `<div class="form-group">`)
2. **Update the JavaScript function:**

```javascript
// Original function:
function calculateSize(chest, height, weight, bodyType) { ... }

// Simplified (only chest and height):
function calculateSize(chest, height) {
    // Remove BMI calculation
    // Remove body type adjustment
    // Keep only chest and height logic
}
```

3. **Update form submission:**
```javascript
const result = calculateSize(chest, height);  // Remove weight, bodyType
```

---

## Troubleshooting

### Calculator Doesn't Show Up

**Check:**
1. Did you paste the complete HTML?
2. Is there a conflicting CSS rule hiding it?
3. Check browser console for JavaScript errors (F12 → Console tab)

**Fix:**
- Add `!important` to the display CSS:
  ```css
  .size-calculator-widget {
      display: block !important;
  }
  ```

### Styles Look Broken

**Check:**
1. Did you include the CSS?
2. Is another stylesheet overriding styles?

**Fix:**
- Wrap all CSS classes with a unique prefix:
  ```css
  .sc-widget { /* instead of .size-calculator-widget */ }
  ```
- Add higher specificity:
  ```css
  div.size-calculator-widget { /* more specific */ }
  ```

### Button Doesn't Work

**Check:**
1. Open browser console (F12)
2. Look for JavaScript errors

**Common causes:**
- JavaScript not loaded
- Another script conflicting
- Form validation blocking submission

**Fix:**
- Wrap the JavaScript in:
  ```javascript
  (function() {
      // All your calculator code here
  })();
  ```

### Wrong Size Recommendations

**Check:**
1. Review your chest ranges (are they correct for your products?)
2. Test with real customer data
3. Check if adjustments are too aggressive

**Fix:**
- Reduce body type adjustments
- Adjust height thresholds
- Widen size ranges to be more forgiving

### Calculator Not Mobile-Friendly

**Check:**
1. Did you include the viewport meta tag?
   ```html
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   ```
2. Is the parent container restricting width?

**Fix:**
- Add to parent container:
  ```css
  .parent-container {
      max-width: 100%;
      padding: 0 15px;
  }
  ```

---

## Support & Updates

### Making Global Changes

All core logic is in the `SIZING_CONFIG` object. This design makes it easy to:
- Update sizing for new inventory
- Adjust for customer feedback
- A/B test different sizing rules

### Tracking Success

Consider adding these metrics:
1. How many customers use the calculator
2. Which sizes are recommended most
3. Return rates for calculator users vs non-users

You can add tracking by inserting analytics code in the form submission handler:
```javascript
// After calculating size, add:
gtag('event', 'size_calculated', {
    'recommended_size': result.size,
    'chest': chest,
    'body_type': bodyType
});
```

### Future Enhancements

Possible additions:
- Save customer measurements in browser (localStorage)
- Compare multiple products
- Size-specific product images
- Integration with inventory (hide out-of-stock sizes)
- Multi-language support

---

## Quick Reference Card

### Most Common Edits

| What to Change | File Location | Line(s) |
|----------------|---------------|---------|
| Size ranges | SIZING_CONFIG.chestRanges | ~260 |
| Button color | .calculate-button background | ~130 |
| Size descriptions | SIZING_CONFIG.sizeDescriptions | ~290 |
| Body type adjustments | SIZING_CONFIG.bodyTypeAdjustment | ~280 |
| Form text (Arabic to English) | HTML labels and placeholders | Various |

### Testing Checklist

- [ ] Calculator appears on product page
- [ ] All form fields work
- [ ] Validation shows errors for invalid inputs
- [ ] "Get My Size" button submits form
- [ ] Size recommendation displays correctly
- [ ] Mobile view looks good (test on phone)
- [ ] All size ranges (S-XXXL) are reachable
- [ ] Edge cases work (very tall, very short, etc.)

---

## Contact for Help

If you need assistance:
1. Check the browser console for errors (F12 → Console)
2. Test with the original unmodified file first
3. Compare your edited version with the original to find differences
4. Test in different browsers (Chrome, Safari, Firefox)

Remember: The calculator is fully self-contained. It doesn't require external libraries, databases, or server-side code. Everything runs in the customer's browser.