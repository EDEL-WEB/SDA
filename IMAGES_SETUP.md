# Images Setup Guide for NYAMASARE SDA Church Website

To make your website look professional and not boring, you need to add high-quality church-related images to the `images/` folder.

## Required Images

### 1. **hero.jpg** (Hero Section Background)
- **Size**: 1920 x 1080 pixels (or larger)
- **File Size**: 200-400 KB
- **Content**: Large inspiring church worship scene, cathedral, or congregation in prayer
- **Why**: This is the first thing visitors see - make it impressive!

### 2. **worship.jpg** (Music & Choir Ministry)
- **Size**: 500 x 400 pixels
- **File Size**: 50-100 KB
- **Content**: Choir singing, musicians performing, or worship band
- **Why**: Shows the musical and spiritual aspects of your church

### 3. **youth.jpg** (Youth Ministry)
- **Size**: 500 x 400 pixels
- **File Size**: 50-100 KB
- **Content**: Young adults/teenagers in group activities, Bible study, or fellowship
- **Why**: Appeals to younger generations and shows youth engagement

### 4. **prayer.jpg** (Prayer & Intercession Ministry)
- **Size**: 500 x 400 pixels
- **File Size**: 50-100 KB
- **Content**: Prayer circle, hands together, spiritual moment, prayer meeting
- **Why**: Captures the spiritual essence of your church

### 5. **children.jpg** (Children's Ministry)
- **Size**: 500 x 400 pixels
- **File Size**: 50-100 KB
- **Content**: Children learning, Bible class, happy kids in a church setting
- **Why**: Shows family-friendly activities and education

### 6. **outreach.jpg** (Community Outreach)
- **Size**: 500 x 400 pixels
- **File Size**: 50-100 KB
- **Content**: Service activities, food distribution, community work, helping others
- **Why**: Demonstrates your commitment to community service

### 7. **family.jpg** (Family & Couples Ministry)
- **Size**: 500 x 400 pixels
- **File Size**: 50-100 KB
- **Content**: Families together, couples, multigenerational fellowship
- **Why**: Shows community and family values

## Where to Find Free Church Images

### Free Stock Photo Sites:
1. **Unsplash** (unsplash.com)
   - Search: "church worship", "prayer", "congregation", "choir"
   - Quality: Excellent
   - License: Free to use

2. **Pexels** (pexels.com)
   - Search: "spiritual", "worship", "prayer", "community"
   - Quality: Excellent
   - License: Free to use

3. **Pixabay** (pixabay.com)
   - Search: "church", "worship", "prayer", "faith"
   - Quality: Great
   - License: Free to use

4. **Praying Hands** (freeimages.com)
   - Dedicated Christian/religious images
   - Various church scenes
   - License: Free

### Paid Options (Better Quality):
1. **Shutterstock** - Professional church photography
2. **Getty Images** - Premium quality
3. **Adobe Stock** - High-end professional images

## How to Add Images

1. Find and download your chosen images
2. Resize them to match the recommended dimensions above
3. Compress them for web (keep under file size recommendations)
4. Place them in the `/home/elder/SDA/images/` folder
5. Name them exactly as listed above:
   - `hero.jpg`
   - `worship.jpg`
   - `youth.jpg`
   - `prayer.jpg`
   - `children.jpg`
   - `outreach.jpg`
   - `family.jpg`

## Image Optimization Tips

### Using Free Tools:
- **TinyPNG/TinyJPG**: Compress images without quality loss
- **Pixlr**: Resize and optimize images
- **GIMP**: Free photo editor
- **ImageMagick**: Command-line tool for batch optimization

### Bash Command (if you have ImageMagick installed):
```bash
# Resize hero image
convert hero.jpg -resize 1920x1080 hero-resized.jpg

# Resize ministry images
for file in *.jpg; do
  convert "$file" -resize 500x400 "${file%.*}-resized.jpg"
done

# Compress all JPGs
mogrify -quality 85 *.jpg
```

## Quick Start Alternative

If you don't have images yet, the website will still work! The images folder will show broken image placeholders. Here are 3 quick options:

### Option 1: Use Placeholder Service (Temporary)
Replace image sources with:
```html
<img src="https://via.placeholder.com/1920x1080?text=NYAMASARE+Church" alt="Church worship">
```

### Option 2: Create Solid Color Backgrounds (CSS)
The CSS already has fallback colors, so images are optional.

### Option 3: Use Your Own Photos
If you have smartphone photos:
1. Take pictures during church events
2. Resize them (1920x1080 for hero, 500x400 for cards)
3. Compress them (use TinyPNG)
4. Add them to the folder

## Quality Standards

✅ **Good Images:**
- Clear and sharp
- Well-lit
- Professional composition
- Appropriate for church setting
- Diverse representation
- Shows real people/activities

❌ **Avoid:**
- Blurry or low resolution
- Dark or underexposed
- Overly generic or stock-looking
- Unrelated content
- Low quality/pixelated images

## File Format Guide

- **JPG/JPEG**: Best for photos and complex images (use this)
- **PNG**: Best for graphics (no need here)
- **WebP**: Modern format, smaller files (optional upgrade)

## Making It Look Professional

1. **Use high-resolution source images** (at least 2000x1500 for originals)
2. **Consistent image style** (all natural lighting or all professional)
3. **Include people** (humanizes the church)
4. **Show activities** (not just empty buildings)
5. **Update seasonally** (keep content fresh)

## After Adding Images

Test the website:
1. Open `index.html` in a browser
2. Check all images load correctly
3. Verify images look good on mobile (resize browser)
4. Ensure no broken image icons appear

## Backup Plan

If images still won't display:
1. Check file names exactly match (case-sensitive on Linux)
2. Verify files are in the `images/` folder
3. Check file extensions are `.jpg` (not `.JPG`)
4. Ensure images are in valid format
5. Check browser console for errors (F12 → Console)

---

**Pro Tip**: The best church websites use real photos from actual events at their church. This builds authenticity and community connection!

Good luck making NYAMASARE SDA Church's website shine! ✨
