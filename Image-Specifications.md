# 📸 Image Specifications for Warehouse in Sitra SEO Page

## Required Images for Optimal SEO Performance

### 1. **warehouse-sitra-main.jpg**
- **Dimensions:** 1200x630px (Facebook Open Graph ratio)
- **Format:** WebP (preferred) or high-quality JPEG
- **File size:** Under 200KB
- **Alt text:** "Warehouse for rent in Sitra, Bahrain - Professional storage facilities"
- **Usage:** Hero section background, social media sharing

### 2. **warehouse-sitra-sizes.webp**
- **Dimensions:** 800x400px
- **Format:** WebP
- **File size:** Under 150KB
- **Alt text:** "Available warehouse sizes in Sitra, Bahrain - from 50m² to 3400m²"
- **Usage:** Warehouse sizes section

### 3. **warehouse-sitra-facilities.webp**
- **Dimensions:** 800x500px
- **Format:** WebP
- **File size:** Under 180KB
- **Alt text:** "Modern warehouse facilities in Sitra, Bahrain - loading docks, security systems, and storage areas"
- **Usage:** Facilities & amenities section

### 4. **warehouse-sitra-hero-bg.webp**
- **Dimensions:** 1920x1080px
- **Format:** WebP
- **File size:** Under 300KB
- **Alt text:** "Sitra Industrial Area warehouse background"
- **Usage:** Hero section background overlay

## Image Optimization Tips

### **WebP Conversion:**
```bash
# Using cwebp (Google's WebP encoder)
cwebp -q 80 input.jpg -o output.webp

# Batch conversion
for file in *.jpg; do cwebp -q 80 "$file" -o "${file%.jpg}.webp"; done
```

### **Compression Guidelines:**
- **Quality setting:** 80-85% for photos
- **Progressive JPEG:** Enable for better loading
- **Lazy loading:** Already implemented in HTML
- **Responsive images:** Use srcset for different screen sizes

### **SEO Best Practices:**
- **Descriptive filenames:** Include location and purpose
- **Alt text:** Descriptive and keyword-rich
- **File size:** Optimize for web (under 200KB each)
- **Dimensions:** Match display size to avoid scaling

## Image Content Suggestions

### **warehouse-sitra-main.jpg:**
- Exterior view of warehouse building
- Clear signage showing "Sitra Industrial Area"
- Professional, well-lit photography
- Include loading docks or trucks if possible

### **warehouse-sitra-sizes.webp:**
- Interior shots showing different warehouse sizes
- Empty spaces to show scale
- Good lighting to highlight space
- Include measurement indicators if possible

### **warehouse-sitra-facilities.webp:**
- Security cameras and access control systems
- Loading docks with forklifts
- Temperature-controlled areas
- Modern warehouse infrastructure

### **warehouse-sitra-hero-bg.webp:**
- Wide-angle shot of Sitra Industrial Area
- Professional business environment
- Good lighting and clear visibility
- Minimal text overlay needed

## Legal Considerations

- **Photo rights:** Ensure you have rights to use all images
- **Model releases:** Required if people are visible
- **Property permissions:** Get permission for interior shots
- **Copyright:** Use only original or licensed images

## Performance Impact

- **Page load speed:** Optimized images improve Core Web Vitals
- **Mobile experience:** Compressed images load faster on mobile
- **SEO ranking:** Fast-loading pages rank higher in Google
- **User experience:** Quick image loading improves engagement

## Backup Formats

If WebP is not supported by older browsers, provide JPEG fallbacks:
```html
<picture>
  <source srcset="image.webp" type="image/webp">
  <img src="image.jpg" alt="Fallback description">
</picture>
```

## Monitoring

- **PageSpeed Insights:** Check image optimization scores
- **Google Search Console:** Monitor Core Web Vitals
- **Analytics:** Track page load times
- **User feedback:** Monitor bounce rates and engagement


