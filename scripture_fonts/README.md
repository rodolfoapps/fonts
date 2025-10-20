# Church of Jesus Christ Scripture Fonts

This directory contains the **Pahoran** font family used for scripture text on the Church of Jesus Christ website.

## Font Information

**Font Family:** Pahoran  
**Source:** The Church of Jesus Christ of Latter-day Saints  
**Usage:** Primary font for scripture verses on churchofjesuschrist.org  

The font stack used for scripture text is:
```css
font-family: "Ensign:Serif", McKay, "McKay ldsLat", Palatino, "Palatino Linotype", Palatino-Roman, Pahoran, "Pahoran ldsLat", "Noto Sans Myanmar", NotoSansMyanmar, SaysetthaldsLao, NotoSerifTamil, serif
```

## Downloaded Files

### WOFF2 Format (Modern browsers)
- `Pahoran-GWebM-Regular-Normal.woff2` - Regular weight, normal style
- `Pahoran-GWebM-Bold-Normal.woff2` - Bold weight, normal style  
- `Pahoran-GWebM-Regular-Italic.woff2` - Regular weight, italic style
- `Pahoran-GWebM-Bold-Italic.woff2` - Bold weight, italic style

### WOFF Format (Fallback for older browsers)
- `Pahoran-GWebM-Regular-Normal.woff` - Regular weight, normal style
- `Pahoran-GWebM-Bold-Normal.woff` - Bold weight, normal style
- `Pahoran-GWebM-Regular-Italic.woff` - Regular weight, italic style
- `Pahoran-GWebM-Bold-Italic.woff` - Bold weight, italic style

## CSS Usage

To use these fonts in your project, include the following CSS:

```css
@font-face {
    font-family: "Pahoran";
    src: url("Pahoran-GWebM-Regular-Normal.woff2") format("woff2"),
         url("Pahoran-GWebM-Regular-Normal.woff") format("woff");
    font-weight: 400;
    font-style: normal;
}

@font-face {
    font-family: "Pahoran";
    src: url("Pahoran-GWebM-Bold-Normal.woff2") format("woff2"),
         url("Pahoran-GWebM-Bold-Normal.woff") format("woff");
    font-weight: 700;
    font-style: normal;
}

@font-face {
    font-family: "Pahoran";
    src: url("Pahoran-GWebM-Regular-Italic.woff2") format("woff2"),
         url("Pahoran-GWebM-Regular-Italic.woff") format("woff");
    font-weight: 400;
    font-style: italic;
}

@font-face {
    font-family: "Pahoran";
    src: url("Pahoran-GWebM-Bold-Italic.woff2") format("woff2"),
         url("Pahoran-GWebM-Bold-Italic.woff") format("woff");
    font-weight: 700;
    font-style: italic;
}

/* Apply to your text */
.scripture-text {
    font-family: "Pahoran", serif;
}
```

## Notes

- The Pahoran font is specifically designed for scripture text and provides excellent readability
- WOFF2 format is preferred for modern browsers due to better compression
- WOFF format is included as a fallback for older browser support
- All font files were downloaded from the official Church of Jesus Christ CDN
