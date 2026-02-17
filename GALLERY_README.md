# CSKIA Website - Gallery Setup

## Gallery Images

The gallery automatically loads images from the `/gallery` directory dynamically.

### Adding More Images

1. Add image files (JPG, PNG, GIF) to the `gallery/` folder
2. The gallery will automatically detect and display them
3. No code changes needed!

### Current Images

- `image-1.jpg` - Fitness/Sports photo
- `image-2.jpg` - Training/Action photo  
- `image-3.jpg` - Group/Events photo

### Image Naming Convention

Images are displayed in alphabetical order. Name them accordingly:
- `image-1.jpg`
- `image-2.jpg`
- `image-3.jpg`
- etc.

## Features

### Carousel Slider
- **Navigation**: Use arrow buttons or arrow keys (← →) to navigate
- **Dot Indicators**: Click any dot to jump to that image
- **Counter**: Shows current image number and total count
- **Auto-layout**: Responsive design for all screen sizes

### Gallery Grid
- **Hover Effect**: Images lift up on hover
- **Click to Navigate**: Click any grid image to view in carousel
- **Responsive Grid**: Adapts from 4 columns on desktop to 1 column on mobile
- **Overlay**: Shows expand icon on hover

## File Structure

```
cskia/
├── CSKIA.html              # Main home page
├── GALLERY.html            # Gallery page
├── gallery/                # Image directory
│   ├── image-1.jpg
│   ├── image-2.jpg
│   └── image-3.jpg
├── gallery-script.js       # Gallery functionality
├── script.js               # Main site functionality
├── data.js                 # Dojo data
├── styles.css              # Shared styles
└── img cskia/
    └── cskia-logo.jpg
```

## Gallery Script Logic

The `gallery-script.js` file:

1. **Loads images automatically** from `/gallery` directory
2. **Renders carousel** with navigation controls
3. **Renders gallery grid** for browsing
4. **Handles keyboard navigation** (arrow keys, escape)
5. **Responsive design** - works on all devices

### No Hardcoding!
✅ Images are loaded dynamically  
✅ Add/remove images without editing code  
✅ Auto-updates carousel and grid  

## Keyboard Shortcuts

- **→** (Right Arrow) - Next image
- **←** (Left Arrow) - Previous image
- **Escape** - Close menus
- **Click dots** - Jump to specific image
- **Click grid images** - Navigate in carousel

## Browser Compatibility

Works on all modern browsers:
- Chrome/Edge
- Firefox
- Safari
- Mobile browsers

## Responsive Breakpoints

- **Desktop** (980px+): 4 columns, 500px carousel height
- **Tablet** (768px): 2-3 columns, 350px carousel height
- **Mobile** (<600px): 1 column, 250px carousel height
